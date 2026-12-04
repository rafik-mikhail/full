# Plan Architecture Change

An agent skill for low-cognitive-load architecture collaboration before coding: it selects one zoom level (`system` C4 container slice or `software` code-like skeleton), skips ceremony on single-module edits, checks accepted ADRs for conflicts, and stops at numbered open questions for human approval before implementation.

## Use the skill

Copy `plan-architecture-change/` (including `references/diagramming-and-notation.md` and `references/brief-and-skeleton-templates.md`) into your agent's skills directory. Invoke when planning a feature, new service, module boundary, or structural refactor.

## Where it fits

This skill is Step 2 of the four-skill architecture workflow in [`full`](../README.md):

| Step | Skill | Role |
|---|---|---|
| 1 | [Map Codebase Architecture](../map-codebase-architecture/) | Extract present-state boundaries, layers, dependencies, and observed violations from code |
| 2 | **Plan Architecture Change** | Agree on a one-screen system brief or code-like module skeleton before writing code |
| 3 | [Record Architecture Decision](../record-architecture-decision/) | Capture cross-cutting rationale, rejected options, and fitness hooks as an immutable ADR |
| 4 | [Audit Architecture Drift](../audit-architecture-drift/) | Check a diff or module in read-only mode against `overview.md`, ADRs, and boundary rules |

## How to test

Follow the [evaluation guide](TESTING.md).

## Notes

[NOTES.md](NOTES.md) covers gotchas, areas for improvement, and the empirical research behind zoom separation, constrained Mermaid notation, and code-like skeleton specifications.
