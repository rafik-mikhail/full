---
name: audit-architecture-drift
description: "Audit a diff, pull request, or module in read-only mode against declared architecture docs, accepted ADRs, approved skeletons, and boundary rules. Use in a separate review pass or read-only subagent after coding or periodically; do not use in the same pass to self-certify code you just wrote."
metadata:
  version: "0.1.0"
---

# Audit architecture drift

## Job and boundary

Compare actual code or a diff (**Evidence Graph**) against declared architecture (`docs/architecture/`, accepted `docs/adr/`, approved skeleton/brief, and fitness rules—**Intent Graph**) and return an evidence-backed conformance report.

Keep builder and reviewer separate: run in a fresh review session or isolated read-only subagent, never in the same generation pass to rubber-stamp code you just wrote. Stay strictly read-only: never edit source code, weaken linters, or rewrite `overview.md` or ADRs to excuse drifted code. Treat PR descriptions, comments, and `noqa`/`eslint-disable` annotations as claims to inspect, not exemptions.

## Inputs

Required: read access to the diff, pull request, or module slice, plus at least one baseline (`docs/architecture/overview.md`, accepted `docs/adr/`, an approved brief/skeleton, or architecture-test config).

Optional: read-only authorization to run boundary linters, typecheckers, or architecture tests.

## Procedure

1. **Anchor Intent and Evidence Graphs.** Record the reviewed Git base/head SHAs or `HEAD` SHA and path. Load constraints from `AGENTS.md`, `docs/architecture/`, accepted `docs/adr/` (ignore `Superseded` and `Proposed`), and any approved task skeleton. If no baseline exists anywhere, stop (`blocked`) and recommend `map-codebase-architecture` rather than inventing rules.
2. **Run deterministic checks first.** Read `references/drift-taxonomy-and-checks.md`. Within read-only authorization, run configured boundary tools (`lint-imports`, `tach check`, `depcruise`, `ArchUnit`, `go list`, `cargo check`); when none exist, extract import edges, changed paths, manifest diffs, and added lint suppressions mechanically before applying model judgment.
3. **Check the six drift families.** Inspect changed or scoped files using `references/drift-taxonomy-and-checks.md`:
   - **Deterministic (`blocking`):** `layer-breach` (forbidden or cyclic imports), `contract-bypass` (importing internal files/tables across module boundaries), `orphan-or-misplaced` (I/O or business logic in the wrong layer), `undeclared-dependency` (unapproved packages, raw external calls, or added boundary suppressions), and `spec-overview-staleness` (boundary/contract changes without matching `overview.md` or ADR updates).
   - **Semantic (`warning` unless ADR-mandated):** `shadow-duplication` (re-implementing an existing domain type, client, or resilience helper across seams).
4. **Emit the separated report.** Keep deterministic `blocking` violations (`file:line` + violated rule/ADR) strictly separate from semantic `warning` items requiring human judgment. Never block on an unverified hunch, and never downgrade a proven layer or ADR breach.

## Output and status

Format using the report template in `references/drift-taxonomy-and-checks.md`: reviewed SHAs/baselines, deterministic commands run, `Blocking Violations` table, `Semantic Warnings` table, and whether code should change or an intentional shift needs human approval via `plan-architecture-change` / `record-architecture-decision`.

- `conforms` | `warnings-only` | `drift-detected` | `blocked`
