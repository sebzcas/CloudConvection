# CloudConvection

**CloudConvection — Distributed Cloud Operation Orchestration Platform**

CloudConvection is a modular platform for orchestrating cloud operations through a distributed task execution engine and an extensible cloud-operation layer, designed to serve as the foundational infrastructure for future LLM-based intelligent cloud orchestration agents.

It brings together two complementary capabilities:

- **Distributed execution** — task dispatch, worker-side consumption, execution leases, retries, cancellation, recovery, batch orchestration, and state reconciliation.
- **Cloud orchestration** — provider abstractions, reusable operation handlers, multi-step cloud workflows, and compensating actions for complex operations.

The project is organized as two cooperating services:

| Component                                                       | Responsibility                                                                                                                                                        |
|-----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **[convec-control](https://github.com/<OWNER>/convec-control)** | Owns task orchestration and authoritative task state. Creates executions, schedules and dispatches work, applies retry/recovery policies, and aggregates batch state. |
| **[convec-runtime](https://github.com/<OWNER>/convec-runtime)** | Consumes dispatched work, acquires execution leases, runs handlers, reports outcomes, and provides cloud-provider and cloud-operation modules.                        |

## Architecture at a glance

```mermaid
flowchart TB
    subgraph Control["convec-control"]
        API["Control API"]
        Scheduler["Scheduler"]
        Orchestrator["Task / Batch Orchestrator"]
        State["Task State & Policy Management"]
        Dispatch["Dispatch Service"]
        API --> Orchestrator
        Scheduler --> Orchestrator
        Orchestrator --> State
        State --> Dispatch
    end

    subgraph Transport["Coordination Infrastructure"]
        DB[("Relational Database\nAuthoritative task state")]
        Redis[("Redis Streams\nDispatch transport")]
    end

    subgraph Runtime["convec-runtime"]
        Consumer["Stream Consumer"]
        Lease["Lease Manager"]
        Executor["Task Executor"]
        Handler["Handler Framework"]
        Consumer --> Lease
        Lease --> Executor
        Executor --> Handler
    end

    subgraph Cloud["Cloud Operation Layer"]
        Providers["Cloud Provider Adapters\nAWS / OpenStack"]
        Operations["Cloud Modules & Handlers"]
        Transactions["Transaction Actions\nCompensation / Rollback"]
        Providers --> Operations
        Operations --> Transactions
    end

    State <--> DB
    Dispatch <--> DB
    Dispatch --> Redis
    Redis --> Consumer
    Lease <--> DB
    Executor <--> DB
    Handler --> Cloud
```

The database is the source of truth for task and execution state. Redis Streams transports dispatch notifications; it is not the authoritative execution-state store.

## Key capabilities

### Distributed execution

- Separates orchestration and task-state management from worker-side execution.
- Uses Redis Streams consumer groups for message consumption and pending-entry recovery.
- Uses database-backed leases and fencing tokens to coordinate execution ownership.
- Acknowledges a stream message after the runtime has successfully acquired the execution lease, rather than waiting for the handler to finish.
- Supports bounded local concurrency, lease renewal, interruption checks, and execution timeouts.
- Distinguishes retryable failures from outcomes requiring reconciliation.
- Recovers uncertain dispatches and expired execution leases through separate control-plane and runtime mechanisms.

### Cloud orchestration

- Provides a common cloud-provider abstraction with AWS and OpenStack implementations.
- Converts provider SDK resources into internal Convec resource models.
- Organizes cloud operations as reusable handlers.
- Includes an OS upgrade workflow composed of ordered actions with forward and compensating operations.
- Includes three migration allocation strategies: Resource Balance, Critical Balance, and Cluster Balance.
- Separates migration planning/allocation from the lower-level migration execution component.

## Example cloud workflows

| Workflow / strategy | Main objective                                                                                                                                    | Implementation area                            |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| OS Upgrade          | Orchestrate a multi-step server OS upgrade, including resource preparation, attachment changes, orchestration, and compensating rollback actions. | `handlers/os_upgrade/`                         |
| Resource Balance    | Identify non-critical VMs on CPU- or memory-hot hosts and select candidate destinations.                                                          | `handlers/balance/resource_balance/`           |
| Critical Balance    | Distribute critical VMs across eligible hypervisors while considering volume and memory characteristics.                                          | `handlers/balance/critical_balance/`           |
| Cluster Balance     | Distribute members of a cluster across eligible hypervisors.                                                                                      | `handlers/cluster_management/cluster_balance/` |

The balance controllers calculate allocation plans. The actual migration lifecycle is handled by the migration component and its calling handlers; allocation logic should not be mistaken for migration execution.

## Repository layout

```text
CloudConvection/
├── README.md
├── docs/
│   └── architecture.md
├── convec-control/
│   ├── README.md
│   └── docs/
│       ├── task-orchestration.md
│       ├── dispatch-and-recovery.md
│       └── batch-orchestration.md
└── convec-runtime/
    ├── README.md
    └── docs/
        ├── execution-lifecycle.md
        ├── handler-development.md
        ├── cloud-providers.md
        ├── cloud-operations.md
        └── migration-allocation.md
```

The component-specific documents are placed next to the component they describe. The root `docs/architecture.md` explains cross-component interactions.

## Important design boundaries

### Delivery is not exactly-once execution

The database and Redis do not participate in one distributed atomic transaction. Dispatch uses a database claim, an idempotent Redis Lua operation, and a conditional database result update. This narrows duplicate-dispatch windows, but it does **not** provide a global exactly-once guarantee.

### Redis acknowledgement is not task completion

The runtime acknowledges a stream message after it has acquired the corresponding database lease. The task may still be running. Task completion is reported to and persisted in the database independently.

### Uncertain outcomes require reconciliation

If a handler cannot be safely stopped or the runtime loses execution ownership, the system can mark an execution as `NEEDS_RECONCILIATION`. This avoids blindly retrying operations whose external side effects may already have occurred.

### Compensating rollback is not an ACID transaction

The OS upgrade workflow uses transaction actions and compensating operations. This is a multi-step orchestration pattern, not a single atomic database transaction.

## Current implementation versus future direction

The distributed execution engine, provider adapters, and the described cloud-operation code are implementation areas in the supplied source baseline. A future LLM-based agent could sit above CloudConvection to plan work and select operations, while CloudConvection provides controlled execution, state tracking, retries, compensation, and recovery.

That agent layer is a **future direction**, not a capability claimed by the current implementation.

## Documentation map

- [Architecture](docs/architecture.md)
- [Control component](convec-control/README.md)
- [Runtime component](convec-runtime/README.md)

## Scope and verification

This repository documents the implementation represented by the supplied source code. It does not claim production-scale benchmark results, end-to-end cloud validation, or deployment evidence unless such evidence is added separately. Configuration examples and deployment instructions should be checked against the actual environment-specific TOML files before use.
