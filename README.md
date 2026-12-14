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

- **[Apache Hudi #20972](https://github.com/apache/hudi/pull/20972)** — Added Flink SQL `VECTOR_SEARCH` support for Hudi tables.
- **[Apache Pulsar #27782](https://github.com/apache/pulsar/pull/27782)** — Closed the backing managed ledger when a factory-created read-only cursor closes, releasing its cached read handles.
- **[Alibaba Nacos #16101](https://github.com/alibaba/nacos/pull/16101)** — Added a metadata-only single-Skill API and Java SDK methods, enabling clients to inspect version metadata first and download the full Skill only when needed. ([Official documentation PR #1181](https://github.com/nacos-group/nacos-group.github.io/pull/1181))
- **[Apache ShardingSphere #40549](https://github.com/apache/shardingsphere/pull/40549)** — Fixed false positives in table metadata consistency checks by comparing metadata structurally and preserving composite index column order.
- **[Alibaba Nacos #16099](https://github.com/alibaba/nacos/pull/16099)** — Passed HTTP and gRPC request targets to auth plugins so they could distinguish endpoints with the same resource and action.
- **[Apache Hudi #20971](https://github.com/apache/hudi/pull/20971)** — Fixed a class-loading conflict by renaming Hudi's bundled `AvroUtils` to avoid shadowing Spark's class.
- **[Apache RocketMQ #11501](https://github.com/apache/rocketmq/pull/11501)** — Stopped the file-copy utility from truncating the source when both paths resolve to the same file, including through hard links.

Also merged [Alibaba Canal #5631](https://github.com/alibaba/canal/pull/5631) (route refresh warnings) and [TaskbarLyrics #74](https://github.com/ANYNC/TaskbarLyrics/pull/74) (Windows 11 taskbar layout).

### Selected Ongoing Contributions

- [Apache Pulsar #27781](https://github.com/apache/pulsar/pull/27781) (_Open · Approved_) — Recover transaction coordinators on broker startup and namespace-bundle acquisition.
- [Apache Dubbo #16428](https://github.com/apache/dubbo/pull/16428) (_Open_) — Add AOT support for Java-config `@Bean` definitions that return a `ReferenceBean`.
- [Apache RocketMQ #11596](https://github.com/apache/rocketmq/pull/11596) (_Open_) — Replace per-offset point lookups with a bounded iterator scan for sequential ConsumeQueue reads.
- [Apache RocketMQ #11650](https://github.com/apache/rocketmq/pull/11650) (_Open_) — Skip accelerated recovery when `messageIndexSafe` is enabled.
- [Apache RocketMQ #11595](https://github.com/apache/rocketmq/pull/11595) (_Open_) — Prevent duplicate delivery of scheduled messages by tracking enqueue completion per attempt.

[View all my pull requests](https://github.com/search?q=is%3Apr+author%3ADrifter-yh&type=pullrequests)

---

## 🚀 What I'm Building

_Both projects are independent, with private repositories; the linked notes cover their architecture at a high level._

### TravelPilot

> High-concurrency ticketing and transaction system with a controlled AI-assisted booking workflow.

TravelPilot separates availability queries from transactional reservations, keeping read-heavy search on a cached path while reservations go through the booking transaction path. Reservations stay consistent under concurrent booking requests, and asynchronous order processing handles the order lifecycle and recovery from interrupted flows. Its AI assistant prepares booking proposals, and a proposal only executes after the user explicitly confirms it.

In a local hot-cache benchmark (10 candidate trains, 100 JMeter threads), median throughput rose from 3,310 to 12,802 queries/s and median per-run P99 latency fell from 41 ms to 13 ms. These are local benchmark results, not production metrics.

`Spring Boot` · `Spring Cloud` · `Redis` · `MySQL` · `RocketMQ` · `ShardingSphere`

[Architecture and benchmark](docs/travelpilot-architecture.md)

### RepoPilot

> AI agent platform for GitHub engineering collaboration.

RepoPilot runs multi-agent investigations across issues, pull requests, and CI, gathering evidence scoped to the selected repository. Workflow execution is traceable, so findings and proposed changes stay tied to the steps that produced them. Proposed GitHub changes go through human review before execution, and fixed-case regression evaluation checks evidence, tool use, and answer quality.

`Python` · `FastAPI` · `LangGraph` · `PostgreSQL` · `Milvus` · `MCP` · `Ragas`

[Architecture and evaluation](docs/repopilot-architecture.md)

---

## 🛠️ Open Source Projects

I maintain plugins for DeepSeek Harness, an open-source runtime for AI agents.

- **[dsh-session-bridge](https://github.com/Drifter-yh/dsh-session-bridge)** — Lets one Session delegate tasks to other Sessions and read their results back.
- **[dsh-tool-policy](https://github.com/Drifter-yh/dsh-tool-policy)** — Applies per-tool-call `allow`, `ask`, and `deny` decisions on top of a default-deny policy, complementing Harness sandboxing and approval. ([npm](https://www.npmjs.com/package/@drifter-yh/dsh-tool-policy))
- **[dsh-think-summary](https://github.com/Drifter-yh/dsh-think-summary)** — Condenses long reasoning steps into short progress summaries while keeping the original reasoning available on demand. ([npm](https://www.npmjs.com/package/@drifter-yh/dsh-think-summary))
- **[dsh-turn-badge](https://github.com/Drifter-yh/dsh-turn-badge)** — Delivers native notifications, an application badge, and a turn-completion indicator when an agent turn ends. ([npm](https://www.npmjs.com/package/dsh-turn-badge))

---

## 🧰 Tech Stack

- **Languages** — Go · Python · Java · TypeScript
- **Backend & Distributed Systems** — FastAPI · PostgreSQL · Redis · MySQL · RocketMQ · Spring Boot · ShardingSphere
- **AI Agent Engineering** — LangGraph · MCP · RAG · Tool Calling · Agent Harness · Evaluation
- **Engineering Tools** — Linux · Docker · Git · Testing · CI/CD
