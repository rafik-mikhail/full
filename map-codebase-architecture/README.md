# Map Codebase Architecture

An agent skill that extracts a concise, evidence-backed baseline architecture map (`docs/architecture/overview.md` or inline summary) from an existing codebase without modifying source code or inventing historical rationale.

## Use the skill

Copy `map-codebase-architecture/` (including `references/extraction-and-overview-format.md`) into your agent's skills directory. Point the agent at a repository or subsystem slice before planning cross-module changes or setting up architecture guardrails.

## Where it fits

This skill is Step 1 of the four-skill architecture workflow in [`full`](../README.md):

| Step | Skill | Role |
|---|---|---|
| 1 | **Map Codebase Architecture** | Extract present-state boundaries, layers, dependencies, and observed violations from code |
| 2 | [Plan Architecture Change](../plan-architecture-change/) | Agree on a one-screen system brief or code-like module skeleton before writing code |
| 3 | [Record Architecture Decision](../record-architecture-decision/) | Capture cross-cutting rationale, rejected options, and fitness hooks as an immutable ADR |
| 4 | [Audit Architecture Drift](../audit-architecture-drift/) | Check a diff or module in read-only mode against `overview.md`, ADRs, and boundary rules |

## How to test

Follow the [evaluation guide](TESTING.md).

## Notes

[NOTES.md](NOTES.md) covers gotchas, areas for improvement, and the empirical literature behind the extraction and notation rules.
