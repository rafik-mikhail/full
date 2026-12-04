# Brief, skeleton, and house-rules templates

Read this reference during Step 3 of `plan-architecture-change` to format a one-screen brief. Omit sections that do not apply rather than padding with boilerplate.

## Template A: System / Container Brief (`system` zoom — C4 Level 1/2)

Use when adding or modifying services, workers, databases, queues, external integrations, or trust boundaries. On an existing codebase, mark `[NEW]`, `[CHANGED]`, or `[REMOVED]` so unchanged areas require zero re-reading.

````markdown
# Architecture Brief: <Feature or System Slice> (C4 Container View)

## 1. Goal and Non-Goals
**Goal:** <1–2 sentences on the problem solved and primary quality constraint (latency, consistency, isolation, cost).>
**Non-goals:**
- <Out-of-scope item 1>
- <Out-of-scope item 2>
- <Out-of-scope item 3>

**Root invariants touched:** <Persistence ownership | Auth/trust boundary | External I/O | Error/retry semantics | None>

## 2. Container Slice
```mermaid
flowchart LR
  client(["Client (HTTPS): Submits checkout"])
  subgraph core["Commerce Platform"]
    orders["Orders API (FastAPI): Creates order & outbox row"]
    db[("Orders DB (PostgreSQL): Orders, outbox")]
    worker["[NEW] Settlement Worker (Python): Polls outbox & charges"]
  end
  stripe["Stripe API (External HTTPS): Card capture"]

  client -->|"POST /orders (HTTPS, Idempotency-Key)"| orders
  orders -->|"writes order + outbox (SQL tx)"| db
  worker -->|"polls locked rows (SQL SKIP LOCKED)"| db
  worker -->|"captures payment (HTTPS)"| stripe
```

## 3. Boundaries Delta
| Module / Container | Owns (data / state) | Depends on | Exposes (API / events) |
|---|---|---|---|
| `orders` | `orders`, `outbox` tables | `Orders DB` | `POST /orders`, `GET /orders/{id}` |
| `settlement-worker` `[NEW]` | Outbox lease & retry state | `Orders DB`, `Stripe API` | Internal metrics only |

## 4. Alternatives Considered
| Option | Key trade-off | Why accepted / rejected |
|---|---|---|
| **A. Transactional outbox + worker (Selected)** | ~1s eventual settlement latency; zero dual-write loss | Accepted: survives Stripe timeouts without holding HTTP connections or losing paid orders. |
| B. Synchronous Stripe call in `POST /orders` | Simplest flow; risks partial state if DB commit fails post-charge | Rejected: violates idempotent recovery under upstream latency spikes. |
| C. Full Kafka broker | High throughput; extra operational container | Rejected: overkill at current volume (<50 req/s). |

## 5. Open Questions (Reply by Number)
1. **Outbox retention:** Purge processed rows after 7 days? — **Default:** 7-day scheduled delete. **Risk if wrong:** missing audit trail if reconciliation runs monthly.
2. **Dead-letter handling:** Halt retries after 8 exponential attempts and alert? — **Default:** Yes (`status = failed_permanent`). **Risk if wrong:** stuck orders require manual replay endpoint.
````

---

## Template B: Software-Layer Skeleton Brief (`software` zoom — C4 Level 3/4)

Use when agreeing on layers, folder placement, module depth, design patterns, and typed contracts inside a codebase before writing implementation bodies. Empirical benchmarks ("Skeleton Coding", 2026) show code-like stubs + concise local/global contracts cut test-error rates nearly in half and reduce code erosion by ~25% compared with prose design documents—provided contracts stay concise rather than over-specified.

````markdown
# Software Architecture Skeleton: <Subsystem / Feature>

## 1. Annotated Directory Skeleton
```text
src/billing/
  domain/          # Pure entities, Money/InvoiceId value objects, domain errors
  ports/           # Abstract gateway & repository protocols (no SDK imports)
  application/     # Use-case orchestrators (ChargeInvoice, RefundInvoice)
  adapters/        # Concrete StripeGateway & PostgresInvoiceRepo implementations
  api/             # FastAPI request/response DTOs and thin route handlers
```

## 2. Layer Dependency Rules and Pattern Map
| Layer | May import | Forbidden imports | Pattern & purpose |
|---|---|---|---|
| `domain` | Standard library only | `ports`, `application`, `adapters`, `api`, ORMs/SDKs | Rich value objects; pure invariant checks |
| `ports` | `domain` | `application`, `adapters`, `api`, SDKs | Ports & Adapters (invert I/O dependencies) |
| `application` | `domain`, `ports` | `adapters`, `api`, HTTP/DB frameworks | Use-case command handlers; transaction boundary |
| `adapters` | `domain`, `ports`, external SDKs | `application`, `api` | Anti-corruption mapping to Stripe / SQL |
| `api` | `application`, `domain` | `adapters` | DTO validation & HTTP status mapping |

**Enforcement target:** `<e.g., .importlinter forbidden contract / dependency-cruiser rule / ArchUnit test>`

## 3. Typed Interface Stubs and Invariants
Keep signatures exact and contracts to 1–2 lines per boundary; omit implementation bodies.

```python
# ports/payment_gateway.py
class PaymentGateway(Protocol):
    async def charge(
        self, *, invoice_id: InvoiceId, amount: Money, idempotency_key: str
    ) -> PaymentReceipt:
        """Pre: amount.is_positive() and idempotency_key is non-empty.
        Raises: TransientGatewayError (retryable), DeclinedError (terminal)."""
        ...
```

**Global invariants (EARS):**
- **G1 (Idempotency):** WHEN `ChargeInvoice.execute` is called multiple times with the same `invoice_id`, the system SHALL issue at most one settled charge via `PaymentGateway.charge`.
- **G2 (Boundary isolation):** WHILE executing inside `domain/` or `application/`, no module SHALL import or catch vendor-specific exceptions from `stripe` or `sqlalchemy`.

## 4. Impact Line and Open Questions (Reply by Number)
**Architectural impact:** Adds `PaymentGateway` port and `tenacity` retry adapter; no new database tables.

1. **Transaction scope:** Commit `charging` state before calling `PaymentGateway.charge`, then mark `paid` in a second transaction? — **Default:** Two short transactions (never hold DB row locks across network I/O). **Risk if wrong:** crash mid-flight leaves invoice in `charging` until reconciliation runs.
````

---

## Template C: Minimal `AGENTS.md` Architecture Block (`<= 20` lines)

When setting up a repository's root `AGENTS.md`, keep always-on context tiny so every routine task pays minimal token cost and defers detailed workflows to skills:

```markdown
## Architecture & Decisions
- Living system & layer map: `docs/architecture/overview.md`
- Accepted decisions (immutable): `docs/adr/`
- Verify boundaries & tests: `<exact lint/arch-test command>`
- Rules:
  1. Check `docs/adr/` and `docs/architecture/overview.md` before changing module boundaries, dependencies, persistence, or public contracts.
  2. Stop and ask if a task conflicts with an accepted ADR; never edit accepted ADRs in place.
  3. Present a one-screen brief or typed skeleton and wait for approval before implementing multi-module changes.
  4. Update `docs/architecture/overview.md` in the same PR whenever boundaries or allowed imports change.
```
