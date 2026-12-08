<div align="center">

# Hi there, I'm Drifter 👋

**Backend Engineering · AI Agent Engineering · Open Source**

📫 [Email](mailto:yanhuo1217@foxmail.com)

</div>

---

## 👨‍💻 About Me

I'm a computer science undergraduate focused on distributed systems and backend engineering. I build AI agents and contribute to upstream open-source projects.

Previously, I worked as a backend engineering intern at a technology company affiliated with China Telecom.

---

## 🤝 Open Source Contributions

### Merged

- **[Alibaba Nacos #16101](https://github.com/alibaba/nacos/pull/16101)** — Added an API and Java SDK methods to check a single Skill's metadata and version without downloading its archive. ([Official documentation PR #1181](https://github.com/nacos-group/nacos-group.github.io/pull/1181))
- **[Apache Hudi #20971](https://github.com/apache/hudi/pull/20971)** — Fixed a class-loading conflict by renaming Hudi's bundled `AvroUtils` to avoid shadowing Spark's class.
- **[Apache ShardingSphere #40549](https://github.com/apache/shardingsphere/pull/40549)** — Fixed false positives in table metadata consistency checks by comparing metadata structurally and preserving composite index column order.
- **[Alibaba Nacos #16099](https://github.com/alibaba/nacos/pull/16099)** — Passed HTTP and gRPC request targets to auth plugins so they could distinguish endpoints with the same resource and action.
- **[Apache RocketMQ #11501](https://github.com/apache/rocketmq/pull/11501)** — Stopped the file-copy utility from truncating the source when both paths resolve to the same file, including through hard links.

Also merged [Alibaba Canal #5631](https://github.com/alibaba/canal/pull/5631) (route refresh warnings) and [TaskbarLyrics #74](https://github.com/ANYNC/TaskbarLyrics/pull/74) (Windows 11 taskbar layout).

### Selected Ongoing Contributions

- [Apache Pulsar #27781](https://github.com/apache/pulsar/pull/27781) (_Open · Approved_) — Recover transaction coordinators when a broker starts or acquires a namespace bundle.
- [Apache Pulsar #27782](https://github.com/apache/pulsar/pull/27782) (_Open · Approved_) — Close the backing ledger when a factory-created read-only cursor closes.
- [Apache RocketMQ #11595](https://github.com/apache/rocketmq/pull/11595) (_Open_) — Prevent duplicate delivery of delayed messages by tracking completion per enqueue attempt.

[View all my pull requests](https://github.com/search?q=is%3Apr+author%3ADrifter-yh&type=pullrequests)

---

## 🚀 What I'm Building

### TravelPilot

> High-concurrency ticketing and transaction system.

TravelPilot reads Redis Hash snapshots in batches with Pipeline. An earlier checkout flow used Lua to pre-deduct cached stock. The current flow uses Redis Lua for admission and conditional MySQL updates for reservations. A transactional outbox, idempotent consumers, delayed closure, and refunds handle order and payment recovery. The agent uses allowlisted tools and requires user confirmation before executing a purchase proposal.

In a local hot-cache A/B test with 10 candidate trains and 100 JMeter threads, median throughput rose from 3,310 to 12,802 queries/s and the median per-run P99 fell from 41 ms to 13 ms.

`Spring Boot` · `Spring Cloud` · `Redis` · `MySQL` · `RocketMQ` · `ShardingSphere`

[Architecture and benchmark](docs/travelpilot-architecture.md)

### RepoPilot

> AI agent for developer collaboration on GitHub.

RepoPilot assigns issue, pull request, and CI investigations to specialist agents and saves workflow and task results. Repository-scoped keyword and vector search gathers evidence, which it reranks before using it in a response. A context budget compacts older tool results while retaining the state needed for later turns.

Proposed GitHub writes go through ActionDraft review and execution logging. Fixed-case regressions check sources, tool use, and answers, with optional Ragas scoring.

`Python` · `FastAPI` · `LangGraph` · `PostgreSQL` · `Milvus` · `MCP` · `Ragas`

[Architecture and evaluation](docs/repopilot-architecture.md)

---

## 🛠️ Open Source Projects

I maintain plugins for DeepSeek Harness, an open-source runtime for AI agents.

- **[dsh-tool-policy](https://github.com/Drifter-yh/dsh-tool-policy)** — Controls tool access with configurable `allow`, `ask`, and `deny` rules and a default-deny policy. ([npm](https://www.npmjs.com/package/@drifter-yh/dsh-tool-policy))
- **[dsh-think-summary](https://github.com/Drifter-yh/dsh-think-summary)** — Turns long reasoning steps into short progress summaries and keeps the original text available on demand. ([npm](https://www.npmjs.com/package/@drifter-yh/dsh-think-summary))
- **[dsh-turn-badge](https://github.com/Drifter-yh/dsh-turn-badge)** — Shows native desktop notifications, an app icon badge, and a window title indicator when an agent turn ends. ([npm](https://www.npmjs.com/package/dsh-turn-badge))

---

## 🧰 Tech Stack

- **Languages** — Java · Go · Python · TypeScript
- **Backend & Distributed Systems** — Spring Boot · Spring Cloud · FastAPI · MySQL · PostgreSQL · Redis · RocketMQ · ShardingSphere
- **AI Agent Engineering** — LangGraph · MCP · RAG · Tool Calling · Agent Harness · Evaluation
- **Engineering Tools** — Linux · Docker · Git · Testing · CI/CD
