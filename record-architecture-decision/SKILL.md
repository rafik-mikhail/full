---
name: record-architecture-decision
description: "Draft, supersede, or review lightweight Architecture Decision Records (ADRs) with rejected alternatives, revisit triggers, and executable confirmation hooks. Use when locking in cross-cutting architectural choices that no single file owns; use plan-architecture-change to explore unsettled designs first."
metadata:
  version: "0.1.0"
---

# Record architecture decision

## Job and boundary

Record one cross-cutting architectural decision as a concise, immutable Markdown ADR (`docs/adr/`) paired with a concrete compliance check.

Keep "why we chose this" (`docs/adr/`) separate from "how the system looks today" (`docs/architecture/overview.md`). Draft new ADRs with `Status: Proposed`. Never mark an ADR `Accepted`, `Rejected`, or `Superseded` without explicit human approval. Never edit the body of an `Accepted` ADR—to change a decision, draft a new superseding ADR. Never invent rationale, constraints, or rejected options absent from human input or repository evidence.

## Inputs

Required: the architectural choice and the concrete problem or constraint driving it.

Optional: an approved brief from `plan-architecture-change`, `docs/adr/`, `docs/architecture/overview.md`, and the repository's linter or test stack.

## Procedure

1. **Apply the decision-worthiness filter.** Read `references/adr-templates-and-fitness-hooks.md`. Write an ADR only when the choice spans modules or services, sets a layer/dependency/persistence/security invariant, adopts or retires a pattern or external dependency, is costly to reverse, or supersedes an existing ADR. If one module owns the choice, state in two sentences why a PR diff suffices (`not-warranted`) and stop.
2. **Check existing `docs/adr/` history.** Match the repository's numbering and naming scheme (default `docs/adr/NNNN-<kebab-title>.md`). Scan accepted ADRs for overlap or conflict; if reversing or narrowing an accepted ADR, record its ID under `Supersedes`.
3. **Verify rationale without padding.** Confirm you have the project-specific driver, the chosen option, and at least one realistic alternative with why it lost **in this context**. If given a bare technology choice with no project constraints, ask one short clarifying question (`needs-context`) instead of inventing textbook pros and cons.
4. **Draft the `Proposed` ADR (< 45 lines).** Follow the template and fitness catalog in `references/adr-templates-and-fitness-hooks.md`:
   - Active decision title and metadata (`Status: Proposed`, `Date`, `Supersedes`, `Affects`).
   - **Context** (2–4 sentences), **Decision** (1–3 crisp sentences or Y-statement), and **Rejected Alternatives** (with context-specific rejection reasons).
   - **Consequences** including explicit **Revisit when** conditions (load, latency, team, or cost thresholds).
   - **Confirmation** naming the deterministic fitness check (import linter, ArchUnit, schema/contract test) or review gate that enforces compliance.
5. **Stop for human approval.** Present the draft and wait before setting `Status: Accepted` or updating a superseded ADR's status header.

## Output and status

Return the complete ADR Markdown, target path `docs/adr/NNNN-<kebab-title>.md`, whether `docs/architecture/overview.md` needs a matching present-state update, and the recommended fitness-rule stub.

- `proposed` | `accepted` | `not-warranted` | `needs-context`
