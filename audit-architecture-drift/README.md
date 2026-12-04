# Audit Architecture Drift

An agent skill that performs an independent, strictly read-only conformance check of a Git diff, pull request, or codebase module against `docs/architecture/overview.md`, accepted `docs/adr/` records, approved skeletons, and repository fitness checks—separating deterministic blocking breaches from semantic design warnings.

## Use the skill

Copy `audit-architecture-drift/` (including `references/drift-taxonomy-and-checks.md`) into your agent's skills directory. Run it in a fresh review session or an isolated read-only subagent after implementation or before merging a pull request. Never have the same agent pass that wrote the code self-certify its own diff.

## Where it fits

This skill is Step 4 of the four-skill architecture workflow in [`full`](../README.md):

| Step | Skill | Role |
|---|---|---|
| 1 | [Map Codebase Architecture](../map-codebase-architecture/) | Extract present-state boundaries, layers, dependencies, and observed violations from code |
| 2 | [Plan Architecture Change](../plan-architecture-change/) | Agree on a one-screen system brief or code-like module skeleton before writing code |
| 3 | [Record Architecture Decision](../record-architecture-decision/) | Capture cross-cutting rationale, rejected options, and fitness hooks as an immutable ADR |
| 4 | **Audit Architecture Drift** | Check a diff or module in read-only mode against `overview.md`, ADRs, and boundary rules |

## How to test

Follow the [evaluation guide](TESTING.md).

## Notes

[NOTES.md](NOTES.md) covers gotchas, areas for improvement, and the empirical literature on LLM-induced architectural drift, builder/reviewer separation, and deterministic vs. semantic guardrails.
