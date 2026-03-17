# Architecture Overview (Proprietary-Safe)

## 1) Mermaid System Diagram
```mermaid
flowchart LR
    A[Signal Ingestion / Collectors] --> B[Normalization + Feature Pipeline]
    B --> C[Orchestrator / Scheduler]
    C --> D[Routing & Policy Layer]
    D --> E[Risk Gates / Kill Switch]
    E --> F[Execution Workers]
    F --> G[Telemetry & Event Logs]
    G --> H[State Stores]
    H --> C
    G --> I[Analytics & Reporting]
    I --> J[Dashboard / Control Plane]
    J --> C

    K[External Integrations
    LLM Providers / Bots / CI Triggers] --> D
    K --> F
    K --> J
```

## 2) Component Inventory

| Component | Function | Claim Tag |
|---|---|---|
| Ingestion/Collectors | Acquires external/internal signals for downstream processing | VERIFIED |
| Feature Pipeline | Normalizes and scores raw events into decision-ready context | VERIFIED |
| Orchestrator | Prioritizes tasks, coordinates loops, and enforces cycle cadence | VERIFIED |
| Routing/Policy Layer | Selects execution path/provider based on context and prior outcomes | VERIFIED |
| Risk Gates | Applies continue/stop/go logic before expensive or high-risk execution | VERIFIED |
| Execution Workers | Runs tasks and records status, duration, and outputs | VERIFIED |
| Telemetry Layer | Captures operational traces, job history, and decision outcomes | VERIFIED |
| State Stores | Persists model state and event history in file/DB-backed stores | VERIFIED |
| Dashboard/Control Plane | Exposes status/health/metrics and operator controls | VERIFIED |
| External Integrations | Connects model providers, messaging, and CI automation | VERIFIED |
| Overall architecture style | Modular monolith with service-like runtime surfaces | INFERRED |

## 3) Data Flow Summary
- [VERIFIED] Data enters via collectors and is transformed by a normalization/scoring pipeline.
- [VERIFIED] The orchestrator pulls prioritized work units and invokes routing policy.
- [VERIFIED] Routing decisions pass through risk gates before execution.
- [VERIFIED] Execution results are logged to telemetry and persisted into state stores.
- [VERIFIED] Telemetry feeds analytics outputs and control-plane views, which influence subsequent orchestration cycles.

## 4) Runtime Surfaces Summary
- [VERIFIED] Runtime surfaces exist for: orchestrator loop, control-plane server, bot/control interface, multiple web applications, and scheduled CI jobs.
- [VERIFIED] At least 7 deployable runtime entry surfaces are present in repository structure.
- [INFERRED] Current runtime topology is likely single-node or lightly distributed, optimized for rapid iteration over strict horizontal scale.

## 5) State and Persistence Summary
- [VERIFIED] Persistence includes append-only JSONL logs and SQLite database artifacts.
- [VERIFIED] Observed local footprints include `state` (~80MB) and `data` (~4.7MB), with multiple DB files present.
- [VERIFIED] Telemetry logs include task, routing, spend, job, and handoff records with timestamps.
- [INFERRED] Storage design favors observability and replayability; next maturity step is managed distributed persistence for higher throughput/fault isolation.

## Plain-English Component Explanations
- [VERIFIED] **Collectors:** bring raw information into the system.
- [VERIFIED] **Pipeline:** cleans and standardizes information so decisions are comparable.
- [VERIFIED] **Orchestrator:** acts as traffic controller for what runs next.
- [VERIFIED] **Routing/Policy:** decides where work should go based on context and history.
- [VERIFIED] **Risk Gates:** stop unsafe or low-confidence actions before they execute.
- [VERIFIED] **Workers:** carry out tasks and report outcomes.
- [VERIFIED] **Telemetry:** records what happened for debugging and learning.
- [VERIFIED] **State Stores:** keep memory/history so the next cycle improves.
- [VERIFIED] **Control Plane:** gives operators visibility and control.
- [VERIFIED] **External Integrations:** connect outside systems needed for execution and monitoring.
