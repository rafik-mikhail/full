# Record Architecture Decision

An agent skill that filters architectural choices for ADR-worthiness, checks existing `docs/adr/` history for conflicts or supersession, and drafts concise Nygard + MADR-minimal ADRs (`Proposed` by default) complete with rejected alternatives, revisit triggers, and executable `Confirmation` fitness hooks.

## Use the skill

Copy `record-architecture-decision/` (including `references/adr-templates-and-fitness-hooks.md`) into your agent's skills directory. Invoke after settling a cross-cutting design choice in [Plan Architecture Change](../plan-architecture-change/) or when superseding an earlier architectural decision.

## Where it fits

This skill is Step 3 of the four-skill architecture workflow in [`full`](../README.md):

| Step | Skill | Role |
|---|---|---|
| 1 | [Map Codebase Architecture](../map-codebase-architecture/) | Extract present-state boundaries, layers, dependencies, and observed violations from code |
| 2 | [Plan Architecture Change](../plan-architecture-change/) | Agree on a one-screen system brief or code-like module skeleton before writing code |
| 3 | **Record Architecture Decision** | Capture cross-cutting rationale, rejected options, and fitness hooks as an immutable ADR |
| 4 | [Audit Architecture Drift](../audit-architecture-drift/) | Check a diff or module in read-only mode against `overview.md`, ADRs, and boundary rules |

## How to test

Follow the [evaluation guide](TESTING.md).

## Notes

[NOTES.md](NOTES.md) covers gotchas, areas for improvement, and the empirical literature on LLM ADR generation, MADR 4.0 confirmation hooks, and executable architectural guardrails.
