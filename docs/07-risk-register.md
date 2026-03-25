# 07 Risk Register

## Risk Matrix

| ID | Risk | Severity | Likelihood | Impact Area | Mitigation |
|----|------|----------|------------|-------------|------------|
| R1 | Full in-memory output buffering causes heap pressure on large exports | High | High | Runtime stability | Add streaming path where possible, enforce payload limits, monitor memory metrics |
| R2 | Synchronous task execution blocks request threads on long reports | High | Medium | Throughput and latency | Introduce async mode with queueing and progress polling |
| R3 | Design datasource mutation may cause shared-state side effects if handles are reused internally | High | Medium | Correctness and tenant isolation | Enforce per-request design isolation assumptions, add defensive cloning or safer injection strategy |
| R4 | No explicit application-level template cache increases repeated load/compile overhead | Medium | High | Performance | Add cache with checksum/mtime invalidation and bounded size |
| R5 | Migration generator baseline does not cover charts/crosstabs/subreports | Medium | High | Migration fidelity | Implement phased fidelity roadmap and unsupported-feature reporting |
| R6 | SQL placeholder and dialect edge cases produce semantic mismatch | Medium | Medium | Data correctness | Add dialect normalization and query verification checks |
| R7 | Limited operational telemetry slows debugging and incident response | Medium | Medium | Operability | Add structured logs, metrics, and error taxonomy |

## Top Priority Risks

### R1: Memory Pressure

Why critical:

- Can impact service availability directly under heavy report sizes or concurrent exports.

Immediate action:

1. Define max payload size policy.
2. Add safeguards and explicit user-facing error for oversized responses.
3. Add payload size metrics and alerting thresholds.

### R2: Blocking Execution

Why critical:

- Long reports can reduce concurrency of request processing.

Immediate action:

1. Introduce asynchronous export endpoint flow.
2. Add timeout policy and cancellation handling.

### R3: Tenant Correctness Under Concurrency

Why critical:

- Potential cross-tenant data correctness risk if mutable objects are reused.

Immediate action:

1. Validate handle isolation assumptions with focused tests.
2. Simplify or centralize tenant context injection strategy.

## Risk Ownership

Suggested ownership split:

1. Runtime performance and memory: plugin maintainers.
2. Migration fidelity roadmap: migration subsystem owners.
3. Observability and SLOs: platform operations maintainers.

## Review Cadence

1. Weekly risk review during implementation.
2. Update severity/likelihood after each milestone.
3. Promote mitigation tasks into sprint backlog when risk score increases.
