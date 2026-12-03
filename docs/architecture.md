# System Architecture

## 1. Architectural responsibilities

CloudConvection is divided into a control plane and an execution runtime. They cooperate through a relational database and Redis Streams, but they have different responsibilities.

| Concern                    | Control                                                     | Runtime                                               |
|----------------------------|-------------------------------------------------------------|-------------------------------------------------------|
| Task and execution records | Owns lifecycle orchestration and state transitions          | Reads execution context and reports execution results |
| Scheduling                 | Creates work according to task/schedule rules               | Does not schedule business tasks                      |
| Dispatch                   | Claims and dispatches eligible executions                   | Consumes stream messages                              |
| Execution ownership        | Detects expired leases and reconciles state                 | Acquires, renews, and releases leases                 |
| Handler invocation         | Does not execute cloud handlers                             | Loads and invokes handlers                            |
| Batch aggregation          | Manages sequential progression and parent state aggregation | Executes child task executions                        |
| Cloud operations           | Provides the task/control entry points                      | Hosts providers, cloud modules, and handlers          |

## 2. Main data and coordination paths

```mermaid
sequenceDiagram
    participant C as Control
    participant DB as Database
    participant R as Redis Streams
    participant W as Runtime Consumer
    participant L as Lease Manager
    participant H as Handler

    C->>DB: Create TaskInstance / TaskExecution
    C->>DB: Claim execution for dispatch
    C->>R: Idempotent XADD via Lua
    C->>DB: Conditionally record dispatch result
    W->>R: XREADGROUP
    W->>DB: Acquire execution lease
    DB-->>W: Lease acquired / rejected
    W->>R: XACK after successful acquisition
    W->>H: Execute handler
    H-->>W: Result / exception
    W->>DB: Report terminal execution outcome
    C->>DB: Observe and reconcile execution result
```

The database is authoritative for task, execution, lease, and result state. Redis Streams provides transport and wake-up delivery.

## 3. Dispatch and execution ownership are separate

A dispatch notification tells a runtime consumer that an execution may be ready. It does not itself grant permission to execute the task.

The runtime must acquire the database lease before invoking a handler. Lease ownership is associated with a `lease_owner` and a `fencing_token`. Lease renewal maintains ownership during long-running execution. A stale worker must not be treated as authoritative after its lease has expired or ownership has moved on.

The runtime acknowledges the stream message after the lease-acquisition transaction has committed. This means Redis pending-entry tracking is not used as a proxy for handler completion.

## 4. Two recovery loops

CloudConvection has distinct recovery responsibilities:

- **Control dispatch recovery** examines executions with uncertain or stale dispatch states. It inspects whether the corresponding stream message exists and may redispatch when policy allows.
- **Runtime pending-entry recovery** uses Redis consumer-group pending-entry mechanisms, including `XAUTOCLAIM`, to recover messages that remain pending.

These mechanisms solve different problems. Control recovery repairs the relationship between persisted dispatch state and Redis transport; runtime recovery reclaims unacknowledged stream entries.

## 5. Failure and uncertainty model

A handler failure is not always safe to retry. A timeout or interrupted operation may have changed cloud resources even when the runtime cannot confirm completion.

The implementation therefore distinguishes ordinary terminal failures from `NEEDS_RECONCILIATION`. In particular:

- ordinary `FAILED` and `TIMEOUT` outcomes are evaluated against retry policy;
- `NEEDS_RECONCILIATION` is not automatically retried by the task retry policy;
- expired execution leases are reconciled rather than blindly retried;
- handler cleanup that cannot be confirmed can result in reconciliation being required.

This is an intentional safety boundary for operations with external side effects.

## 6. Cloud operation layer

The runtime contains provider adapters, resource converters, cloud modules, and operation handlers. The provider layer normalizes selected AWS and OpenStack resources into internal Convec models. Handlers compose these capabilities into business operations.

The OS upgrade handler demonstrates a sequence of transaction actions with execute and rollback functions. The balance handlers demonstrate planning strategies that produce migration allocations. Allocation and execution remain separate stages.

## 7. Delivery semantics and guarantees

The dispatch operation is designed to be idempotent within Redis while the indexed stream entry remains available. It does not make the database update and Redis append atomic.

Consequently, documentation and integrations must not claim exactly-once delivery or exactly-once execution. The practical model is:

1. duplicate notifications may occur;
2. database lease acquisition decides which runtime may execute;
3. fencing and state checks protect execution ownership;
4. reconciliation handles outcomes that cannot be safely classified.

## 8. Future extension point

An agent or workflow-planning layer could call CloudConvection operations in the future. Such a layer would make decisions about what to do; the existing control/runtime system would remain responsible for controlled dispatch, execution ownership, state tracking, and recovery. This is an architectural extension point, not a currently implemented LLM agent.
