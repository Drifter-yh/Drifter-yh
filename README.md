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

- **[Apache RocketMQ #11501](https://github.com/apache/rocketmq/pull/11501)** — Prevented the file-copy utility from truncating the source when both paths point to the same file.
- **[Apache Hudi #20971](https://github.com/apache/hudi/pull/20971)** — Resolved a Spark class-loading conflict by keeping Hudi's bundled `AvroUtils` from shadowing Spark's.
- **[Alibaba Nacos #16099](https://github.com/alibaba/nacos/pull/16099)** — Passed request targets to auth plugins so they could distinguish endpoints with the same resource and action.
- **[Alibaba Nacos #16098](https://github.com/alibaba/nacos/pull/16098)** — Corrected the lock authorization docs to reflect the gRPC handler's permission checks.
- **[TaskbarLyrics #74](https://github.com/ANYNC/TaskbarLyrics/pull/74)** — Prevented embedded lyrics from obscuring Windows 11 taskbar controls when space was tight.

### Selected Ongoing Contributions

- [Apache Pulsar #27782](https://github.com/apache/pulsar/pull/27782) (_Open · Approved_) — Close the backing ledger when a factory-created read-only cursor closes.
- [Apache Pulsar #27781](https://github.com/apache/pulsar/pull/27781) (_Open · Changes Requested_) — Recover transaction coordinators on broker startup and bundle acquisition.
- [Alibaba Nacos #16101](https://github.com/alibaba/nacos/pull/16101) (_Open_) — Add a metadata-only API for querying a single Skill.
- [Apache RocketMQ #11595](https://github.com/apache/rocketmq/pull/11595) (_Open_) — Prevent duplicate delivery of delayed messages by tracking completion per enqueue attempt.

[View all my pull requests](https://github.com/pulls?q=is%3Apr+author%3ADrifter-yh)

---

## 🚀 What I'm Building

### TravelPilot

> High-concurrency ticketing and transaction system.

TravelPilot handles concurrent ticket purchases with Redis caching and transactional inventory controls. It shards ticketing data and uses idempotent operations and reliable messaging to keep state consistent across services. Its AI agent prepares purchase proposals for users to confirm.

In local load tests, Redis pipelining increased hot-cache throughput from 3.3k to 12.8k QPS and reduced P99 latency from 41 ms to 13 ms.

`Spring Boot` · `Spring Cloud` · `Redis` · `MySQL` · `RocketMQ` · `ShardingSphere`

### RepoPilot

> AI agent for developer collaboration on GitHub.

RepoPilot coordinates work on GitHub issues and pull requests with LangGraph tool calling and multi-agent workflows. It grounds responses in repository evidence through retrieval-augmented generation (RAG) and manages context across steps. It saves execution state and records workflow traces so developers can review how a task ran. It integrates tools through the Model Context Protocol (MCP) and uses Ragas for evaluation.

`Python` · `FastAPI` · `LangGraph` · `PostgreSQL` · `Milvus` · `MCP` · `Ragas`

---

## 🛠️ Open Source Projects

I maintain plugins for DeepSeek Harness, an open-source runtime for AI agents.

- **[dsh-tool-policy](https://github.com/Drifter-yh/dsh-tool-policy)** — Controls tool access with configurable `allow`, `ask`, and `deny` rules and a default-deny policy. ([npm](https://www.npmjs.com/package/@drifter-yh/dsh-tool-policy))
- **[dsh-think-summary](https://github.com/Drifter-yh/dsh-think-summary)** — Turns long reasoning steps into short progress summaries and keeps the original text available on demand. ([npm](https://www.npmjs.com/package/@drifter-yh/dsh-think-summary))
- **[dsh-turn-badge](https://github.com/Drifter-yh/dsh-turn-badge)** — Shows native desktop notifications, an app icon badge, and a window title indicator when an agent turn ends. ([npm](https://www.npmjs.com/package/dsh-turn-badge))

---

## 🧰 Tech Stack

- **Languages** — Java · Go · Python
- **Backend & Distributed Systems** — Spring Boot · Spring Cloud · FastAPI · MySQL · PostgreSQL · Redis · RocketMQ · ShardingSphere
- **AI Agent Engineering** — LangGraph · MCP · RAG · Tool Calling · Agent Harness · Evaluation
- **Engineering Tools** — Linux · Docker · Git · Testing · CI/CD
