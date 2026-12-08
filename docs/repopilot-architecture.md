# RepoPilot architecture

RepoPilot is a GitHub collaboration agent platform for investigating issues, pull requests, and CI runs in a selected repository. Its FastAPI backend lets developers inspect the evidence behind a response, review how a workflow ran, and approve proposed GitHub writes.

## Conversation and specialist workflows

```mermaid
flowchart TD
    Chat["ChatAgent model and tool loop"] -->|"Structured investigation"| Planner["Planner builds dependent tasks"]
    Planner --> Orchestrator["Orchestrator schedules ready tasks"]
    Orchestrator --> Specialists["Issue, pull request, and CI agents"]
    Specialists --> Observer["Observer checks evidence and task outcomes"]
    Observer -->|"Bounded replan"| Planner
    Observer -->|"Ready to report"| Synthesis["Synthesis returns findings and evidence"]
    Chat -.-> Records[("PostgreSQL execution records")]
    Orchestrator -.-> Records
    Synthesis -.-> Records
```

LangGraph drives ChatAgent's model and tool loop. A separate Python scheduler runs specialist workflows. The Planner emits typed tasks and their dependencies, and the Orchestrator runs ready tasks concurrently and records failures or skips. The Observer checks evidence and can request a bounded replan. Synthesis turns the results into a report with evidence and open questions.

PostgreSQL persists `AgentRun`, `AgentWorkflowRun`, and `AgentTaskRun` records. These records give the application a history of chat executions, workflow outcomes, and individual task results. The conversation layer also uses the Model Context Protocol (MCP) for configured memory tools.

## Repository-scoped retrieval

PostgreSQL holds document chunks and metadata, and Milvus indexes their embeddings. A repository ID resolved on the server scopes both keyword and vector search. BM25 matches terms such as symbols and error messages, while vector search finds related passages. The retriever fuses and deduplicates the candidates, reranks them, and attaches source references to the selected evidence. Configured knowledge retrieval can use a model reranker, with a heuristic fallback.

## Context budget and rehydration

The context budget allocates model input space to instructions, recent turns, tool observations, memory, and repository evidence while reserving room for the response. Under pressure, the system compacts older tool results first and summarizes older conversation history when needed. It retains the original events so later turns can reconstruct active files, skills, or recent tool state and revisit the evidence behind a summary.

## Approval and execution audit

Supported GitHub writes, such as creating an issue or posting a comment, start with an ActionDraft that a user can review. Confirmation checks the actor and the target before execution. A revised proposal supersedes the earlier draft and requires fresh approval. The audit record links the draft, actor, target, and execution outcome.

## Fixed-case evaluation

A fixed case set can specify expected sources, tool calls, and answer checks. The runner records a fingerprint of the suite and the evaluation configuration so equivalent runs can be compared. Deterministic checks catch missing sources or tools. When configured, Ragas adds metrics for retrieval and answer quality, including faithfulness to the retrieved evidence. Saved evidence can be rescored without rerunning the original workflow.
