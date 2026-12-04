# ADR templates, decision filter, and executable fitness hooks

Read this reference during Steps 1 and 4 of `record-architecture-decision`.

## 1. Decision-worthiness filter

| Change type | Right artifact | Why |
|---|---|---|
| Cross-cutting boundary, layer rule, persistence/queue choice, auth model, error strategy, or pattern spanning modules | **New ADR** (`docs/adr/`) + update `docs/architecture/overview.md` when implemented | No single file owns the rule; future engineers and agents will violate or re-litigate it without recorded rationale. |
| Reversing or narrowing an accepted ADR | **New superseding ADR** + status header update on old ADR | Preserves immutable audit history of what changed and why. |
| Adding a new module that follows existing layer and pattern rules | Update `docs/architecture/overview.md` module table only | Present state changed, but no new architectural rule or trade-off was introduced. |
| Internal algorithm, helper signature, or local refactor inside one module | Plain PR diff and unit tests | Recording ADRs for local code details creates noise that hides real decisions. |

## 2. Concise ADR template (Nygard + MADR 4.0 Confirmation)

Keep the record under 45 lines so humans and agents read it completely every time:

```markdown
# ADR-0007: Use transactional outbox in PostgreSQL for order events

- **Status:** Proposed
- **Date:** 2026-12-04
- **Supersedes:** None
- **Affects:** `src/orders/`, `src/settlement_worker/`

## Context

`POST /orders` must persist the order and trigger payment capture plus email notification. Calling Stripe synchronously inside the HTTP handler risks unrecorded charges if the database commit fails afterward, while adding Kafka introduces a new stateful broker for a team handling ~20 orders/minute.

## Decision

In the context of checkout creation, facing dual-write inconsistency risk and low operational headcount, we will write `Order` and an `outbox_events` row in one PostgreSQL transaction and poll `outbox_events` with `FOR UPDATE SKIP LOCKED` from `settlement_worker`, accepting ~1 second of eventual dispatch latency.

## Rejected Alternatives

- **Synchronous Stripe call inside `POST /orders`:** Rejected because network timeouts hold DB connections and crash-after-charge leaves orphan captures.
- **Dedicated Kafka / RabbitMQ broker:** Rejected because current throughput (<50 orders/min peak) does not justify operating and monitoring an extra cluster.
- **PostgreSQL `LISTEN/NOTIFY` alone:** Rejected because notifications are ephemeral and dropped if the worker restarts.

## Consequences

- **Good:** Atomic persistence of domain state and outbound events using existing PostgreSQL backups and transactions.
- **Bad:** Polling adds ~1s median latency and table bloat if processed rows are not pruned; downstream handlers must be idempotent.
- **Revisit when:** Sustained outbox write rate exceeds 500 events/second or p95 dispatch latency must stay under 100 ms (evaluate CDC via Debezium or a dedicated broker).

## Confirmation

- **Automated check:** `.importlinter` contract forbidding `src/orders/api` from importing `stripe` directly; integration test asserting rollback of both `orders` and `outbox_events` on validation failure.
- **Review check:** Any new external side effect in `src/orders/` must enqueue an outbox event rather than making inline HTTP calls.
```

## 3. Supersession protocol (immutable history)

When human approval is given to supersede `ADR-0003` with `ADR-0008`:

1. Write `docs/adr/0008-<new-slug>.md` with `- **Status:** Accepted` and `- **Supersedes:** [ADR-0003](0003-<old-slug>.md)`.
2. In `docs/adr/0003-<old-slug>.md`, change **only** the status line to `- **Status:** Superseded by [ADR-0008](0008-<new-slug>.md) on YYYY-MM-DD`. Leave Context, Decision, and Consequences untouched.
3. Update `docs/architecture/overview.md` and the corresponding linter/fitness test in the same PR so active agent context and CI gates reflect `ADR-0008`.

## 4. Executable Confirmation / Fitness Function catalog by stack

Passive prose rules in `AGENTS.md` or ADRs suffer ~33% non-compliance on repository-scale agent tasks (*ContextCov*, 2026), whereas deterministic structural checks eliminate architectural layer violations. Always pair structural ADRs with the lightest native tool in the repo's ecosystem:

| Ecosystem | Layer / import boundary tool | How the rule is expressed |
|---|---|---|
| **Python** | `import-linter` (`.importlinter`) or `tach` (`tach.toml`) | `type = layers` or `type = forbidden` contracts (`source_modules` -> `forbidden_modules`); `tach check` enforces declared `depends_on` per module in milliseconds. |
| **TypeScript / JS** | `dependency-cruiser` (`.dependency-cruiser.cjs`) or `eslint-plugin-boundaries` | `forbidden` rules with `from: { path: "^src/domain" }` and `to: { path: "^src/(adapters|api)" }`. |
| **Java / Kotlin** | `ArchUnit` or `Konsist` | JUnit test: `layeredArchitecture().consideringAllDependencies().layer("Domain").mayNotAccessAnyLayer()`. |
| **C# / .NET** | `ArchUnitNET` or `NetArchTest` | Unit test: `Types.InNamespace("App.Domain").ShouldNot().HaveDependencyOn("App.Infrastructure")`. |
| **Go** | Compiler `internal/` packages + `depguard` or `go-arch-lint` | Place private module implementations under `internal/`; block forbidden package prefixes in `golangci-lint` (`depguard`). |
| **Rust** | Cargo workspace crates + visibility (`pub(crate)`) | Split layers into separate workspace crates (`domain`, `application`, `adapters`); Cargo's acyclic crate graph prevents upward imports at compile time. |
| **PHP / Ruby / Elixir** | `Deptrac` or `PHPat` (PHP); `Packwerk` (Ruby); `Boundary` (Elixir) | Declarative YAML/package boundary manifests checked in CI. |
| **Any stack (zero-dep)** | Small CI test script or `ast-grep` rule | Parse imports or AST nodes (for example, forbid `import stripe` outside `src/adapters/stripe/`) and exit non-zero on match. |
