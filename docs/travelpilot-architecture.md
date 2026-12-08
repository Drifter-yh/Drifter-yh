# TravelPilot Architecture Overview

## Project Overview

TravelPilot is a Spring-based railway ticketing prototype built for frequent availability searches and concurrent bookings. It separates cached queries from transactional reservations, uses asynchronous order processing, and lets an AI assistant help users prepare booking requests.

## System Architecture

```mermaid
flowchart TD
    User["User"] --> Client["Web Client"]
    User --> Agent["AI Assistant"]
    Client --> Ticketing["Ticketing Services"]
    Agent -->|"User-approved request"| Ticketing
    Ticketing --> Query["Availability Query"]
    Query --> Cache[("Redis Cache")]
    Ticketing --> Inventory["Reservation & Inventory"]
    Inventory --> DB[("MySQL")]
    Inventory --> Events["Order Lifecycle Events"]
    Events --> MQ["RocketMQ"]
    MQ --> Orders["Order & Payment Processing"]
```

## Core Design

- **Read/Write Separation** — Availability queries use Redis caching and pipelined reads. Reservations follow a separate transaction path.
- **Inventory Consistency** — MySQL is the authoritative source for inventory and reservations under concurrent booking requests.
- **Asynchronous Processing** — Order and payment services use asynchronous events to process the order lifecycle, with support for duplicate requests and recovery.
- **Controlled Agent Execution** — The assistant retrieves ticketing information and prepares booking proposals. The ticketing service executes a proposal after the user confirms it.

## Technology Stack

Spring Boot · Spring Cloud Alibaba · Redis · MySQL · RocketMQ · ShardingSphere · pgvector (optional assistant retrieval)

## Performance Snapshot

The table summarizes a local A/B test of hot-cache availability queries. The results are medians for throughput and per-run P99 latency under that workload.

| Metric | Serial Reads | Pipelined Reads |
| --- | ---: | ---: |
| Throughput (queries/s) | 3,310 | 12,802 |
| P99 Latency (ms) | 41 | 13 |
