# TravelPilot architecture

TravelPilot is a railway ticketing prototype. It separates frequent route and seat queries from seat reservations, which need a consistent inventory decision even when many users request the same trip. The Spring Boot and Spring Cloud Alibaba services use Redis for availability reads, MySQL for transactional state, ShardingSphere for sharded tables, and RocketMQ for asynchronous order processing.

## System overview

```mermaid
flowchart TD
    Client["Web client"] --> Ticket["Ticket service"]
    Client --> Agent["Assistant with allowlisted tools"]
    Agent -->|"User confirms purchase proposal"| Ticket
    Ticket -->|"Query availability"| Cache[("Redis train snapshots")]
    Ticket -->|"Request a reservation"| Gate["Redis Lua admission"]
    Gate --> Store[("MySQL inventory, reservation, and outbox")]
    Store --> Relay["Outbox relay"]
    Relay --> MQ["RocketMQ"]
    MQ --> Order["Idempotent order consumer"]
    Order --> Close["Delayed order closure"]
    Order --> Pay["Payment and late-payment refund"]
```

## Availability queries

A route and travel date resolve to an ordered list of candidate trains. Redis stores the list separately from the Hash snapshot for each train. After fetching the index, the service sends the train Hash reads as a Pipeline batch. Both modes read the same keys. Batching reduces the number of network round trips the request waits for.

When a required snapshot is missing, the service acquires a lock for the route and date and checks the cache again before rebuilding from MySQL. This double-checked locking prevents requests waiting on the same lock from repeating the rebuild. A bounded wait keeps the query path responsive, with a direct database fallback when needed. Displayed availability can lag behind live inventory, so checkout checks availability again.

## Inventory, orders, and payments

1. **Reservation.** The current V5 path uses Redis Lua to acquire an admission token. MySQL conditionally decrements inventory when sufficient stock exists. The inventory update, reservation, and outbox event commit in the same database transaction. A request key and payload fingerprint identify retries and reject conflicting reuse of the same key.
2. **Order creation.** An outbox relay publishes the committed reservation event through RocketMQ. The order service records handled messages in an inbox so a repeated delivery can be acknowledged without creating another order.
3. **Closure and compensation.** A delayed message attempts to close an unpaid order. Conditional order transitions arbitrate between closure and a payment callback, and an accepted close releases the reservation. A payment that succeeds after closure triggers an idempotent full refund.

The earlier V3 checkout path used Lua to pre-deduct Redis inventory before the SQL update. V5 uses Lua for admission and puts stock correctness in the MySQL transaction. This keeps transient Redis state out of the final reservation decision.

## Controlled assistant execution

The agent can query through registered tools and prepare a purchase proposal. The backend checks proposal ownership, consumes a short-lived confirmation token bound to the user and proposal, and revalidates business conditions before calling the ticket service. The proposal record retains the execution outcome. An optional pgvector index supports retrieval of ticketing guidance.

## Local hot-cache benchmark

An August 2026 A/B test compared serial and pipelined Hash reads on the same V3 ticket-query build. Apache JMeter 5.6.3 ran on the same machine as the ticket service and sent HTTP requests directly to it. Both modes used one warmed index and ten complete train snapshots in the same standalone Redis instance.

The test used 100 closed-loop threads, a fresh service JVM for each round, 30 seconds of warm-up, and 60 seconds of measurement. Three measured runs per mode were interleaved. A run with load-generator port-binding errors was repeated under the same settings. The table uses the median of each mode's three measured runs.

| Metric | Serial reads | Pipelined reads |
| --- | ---: | ---: |
| HTTP throughput (queries/s) | 3,310 | 12,802 |
| HTTP P99 latency (ms) | 41 | 13 |

P99 is the 99th-percentile request latency in each run. These measurements describe direct hot-cache availability queries under this workload. Gateway traffic, cache rebuilds, and checkout were outside the workload.
