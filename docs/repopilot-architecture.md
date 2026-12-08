# RepoPilot Architecture Overview

## Project Overview

RepoPilot is an agent platform for GitHub collaboration. It coordinates specialist agents to investigate issues, pull requests, and CI results, and uses evidence from the selected repository to explain its findings. Developers can review workflow history and approve proposed GitHub changes.

## System Architecture

```mermaid
flowchart TD
    Developer["Developer"] --> Chat["Conversational Agent"]
    Chat --> Planning["Task Planning & Orchestration"]
    Planning --> Specialists["Specialist Agents"]
    Chat --> Retrieval["Repository-Scoped Retrieval"]
    Specialists --> Evidence["Evidence Review"]
    Retrieval --> Evidence
    Evidence --> Report["Findings & Report"]
    Report --> Developer
    Chat -.-> History[("Execution History")]
    Planning -.-> History
    Report -.-> History
    Chat -->|"Proposed write"| Approval["Human Review"]
    Developer --> Approval
    Approval --> GitHub["GitHub Write Operations"]
```

## Core Design

- **Multi-Agent Orchestration** — Task planning coordinates specialist agents for investigations that span issues, pull requests, and CI.
- **Repository-Scoped Retrieval** — Keyword and semantic search gather relevant evidence from the selected repository.
- **Context Management** — The conversational agent manages the history and evidence needed for longer multi-turn investigations.
- **Human-in-the-Loop** — Proposed GitHub write operations require a user's review and confirmation before execution.
- **Evaluation & Traceability** — Execution history shows how an investigation ran. Fixed-case evaluation checks evidence, tool calls, and answer quality.

## Technology Stack

Python · FastAPI · LangGraph · PostgreSQL · Milvus · MCP · Ragas
