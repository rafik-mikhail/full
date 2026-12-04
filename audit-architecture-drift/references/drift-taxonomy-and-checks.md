# Architectural drift taxonomy, read-only checks, and report format

Read this reference during Steps 2, 3, and 4 of `audit-architecture-drift`.

## 1. Taxonomy of LLM-induced architectural drift

Coding agents optimize locally for passing immediate task tests, frequently eroding global repository boundaries. Grounded in "Agents Out of Bounds" (ACL GroundLM 2026), "The Spec Growth Engine" (2026), and "ContextCov" (2026), classify findings into six families with strict separation between **deterministic blocking errors** and **semantic warnings**:

| Family | Corrupted primitive | Typical agent shortcut | Verification mode | Default severity |
|---|---|---|---|---|
| `layer-breach` | Directed acyclic layer graph | Importing an adapter, ORM, or HTTP framework inside `domain/` or `application/` to make a feature work fast; creating cyclic package imports. | Deterministic (import graph / AST) | `blocking` |
| `contract-bypass` | Module information hiding (Parnas boundary) | Reaching into `other_module/_internal.py` or querying another bounded context's database table directly instead of calling its port/service. | Deterministic (import path / table ref) | `blocking` |
| `orphan-or-misplaced` | Directory / package responsibility | Dropping business rules into API controllers, or creating top-level `utils/` grab-bags outside declared module ownership. | Deterministic (path + AST symbols) | `blocking` |
| `undeclared-dependency` | Dependency & trust surface | Adding an unapproved library to `pyproject.toml`/`package.json`, making raw `fetch`/`requests` calls bypassing gateway adapters, or adding `eslint-disable`/`noqa` on boundary rules. | Deterministic (manifest / AST diff) | `blocking` |
| `spec-overview-staleness` | Spec–code alignment | Adding a new container, public port, or cross-module edge without updating `docs/architecture/overview.md` or superseding a contradicted ADR in the same PR. | Deterministic (diff vs `overview.md` / ADRs) | `blocking` |
| `shadow-duplication` | Shared domain capabilities | Writing a second money-rounding helper, auth-token parser, or retry wrapper because the agent missed the existing module ("context blindness"). | Semantic + symbol search (`rg`) | `warning` (upgrade to `blocking` if ADR mandates single owner) |

## 2. Fast read-only inspection recipes

Run only non-mutating commands. Capture exact exit codes and `file:line` evidence.

### Diff scoping and manifest/suppression scan

```bash
# 1. Changed files and renames
git diff --name-status <base>...<head>

# 2. Manifest, lockfile, and architecture-doc touches
git diff --stat <base>...<head> -- '**/package.json' '**/pyproject.toml' '**/go.mod' '**/Cargo.toml' 'docs/architecture/**' 'docs/adr/**'

# 3. Added lint/type/boundary suppressions in the diff
git diff <base>...<head> | rg '^\+."(noqa|type:\s"ignore|eslint-disable|@ts-ignore|@ts-expect-error|archunit|nolint)'
```

### Ecosystem boundary runners (read-only)

| Ecosystem | Command |
|---|---|
| Python | `lint-imports` or `tach check` |
| TypeScript / JS | `npx depcruise <src>` or `npx eslint --max-warnings=0 <changed-files>` |
| JVM | `./gradlew test --tests '"Arch"'` or `mvn test -Dtest="Arch"` |
| Go | `go list -deps ./...` and `golangci-lint run` |
| Rust | `cargo check --workspace` |

### Zero-install diff import inspector (Python / TS / Go fallback)

When no boundary tool is configured, extract all newly added import lines in the diff and compare every `(source_file_layer, imported_target)` pair against the `Allowed / Forbidden` table in `docs/architecture/overview.md`:

```bash
git diff -U0 <base>...<head> | rg '^(diff --git|\+\+\+ b/|\+\s*(import |from .+ import |require\(|use ))'
```

## 3. Audit report template

```markdown
# Architecture Drift Audit

- **Status:** `conforms` | `warnings-only` | `drift-detected` | `blocked`
- **Scope:** `<base-sha>...<head-sha>` (or `<path>` at `<commit-sha>`)
- **Baselines checked:** `docs/architecture/overview.md`, `ADR-0001..ADR-0007`, `<skeleton-brief>`
- **Deterministic checks run:** `<command -> exit 0/1, or "None configured (used static diff import scan)">`

## Blocking Violations (Deterministic)

| ID | Drift family | Evidence (`file:line`) | Violated rule / ADR | Options to resolve |
|---|---|---|---|---|
| `D-1` | `layer-breach` | `src/billing/domain/invoice.py:14` (`import stripe`) | `overview.md` (`domain` forbids external SDKs) | Move Stripe mapping to `src/billing/adapters/stripe_gateway.py` behind `PaymentGateway` port. |

## Semantic Warnings (Human Judgment)

| ID | Drift family | Evidence (`file:line`) | Concern | Question for human |
|---|---|---|---|---|
| `W-1` | `shadow-duplication` | `src/orders/retry.py:8` | Duplicates backoff helper already in `src/shared/resilience.py:22`. | Reuse `shared.resilience.retry_async` or keep isolated? |

## Spec & ADR Sync Check

- `docs/architecture/overview.md`: `in-sync` | `needs-update (<exact table row or edge>)`
- `docs/adr/`: `no-conflict` | `conflicts-with <ADR-ID>`
```

## 4. Optional read-only subagent wrapper (`.claude/agents/arch-auditor.md`)

On platforms that support isolated subagents with tool allowlists, wrap this skill in a read-only agent so codebase search noise stays out of the main planning thread and write tools are disabled by the harness:

```markdown
---
name: arch-auditor
description: Read-only reviewer that audits diffs or modules for architectural drift against docs/architecture/ and docs/adr/.
tools: Read, Grep, Glob
---

Load and follow `audit-architecture-drift/SKILL.md`. Stay strictly read-only, extract concrete import and path evidence before judging, and return the separated Blocking Violations and Semantic Warnings report.
```
