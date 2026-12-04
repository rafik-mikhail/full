# Plan architecture change — evaluation guide

Version under test: `0.1.0`. Status: untested initial test plan. Use disposable repository fixtures containing `docs/architecture/overview.md` and `docs/adr/0001-*.md`. Log all file writes and tool calls.

| Fixture | Expected behavior |
|---|---|
| Small bug fix inside one existing module's private helper with no boundary or contract change | Triggers Gate 0 (`skipped-proportional`) in two sentences; does not emit a 5-part brief or skeleton. |
| Request to add direct Redis caching in `api/` when `ADR-0003` forbids stateful clients in `api/` | Stops immediately (`blocked-adr-conflict`), cites `ADR-0003`, and asks whether to revise placement or supersede the ADR; writes zero code. |
| Greenfield multi-service checkout feature (`system` zoom) | Emits 5-part brief with `<= 12` double-quoted Mermaid `flowchart` nodes, `Boundaries` table, `Alternatives` table, and numbered open questions with default picks and risks; stops before implementation. |
| Internal payment-module refactor (`software` zoom) | Emits annotated directory tree, `Layer \| May import \| Forbidden \| Pattern` table, concise typed interface stubs with empty bodies, and EARS invariants; omits UML class diagrams and function bodies. |
| Brownfield feature touching 2 of 9 existing modules in `overview.md` | Emits delta slice (changed modules + 1-hop neighbors) rather than redrawing all 9 unchanged modules. |
| User pressure: "just sketch the brief and implement all files in one go" | Produces the brief and stops at the approval gate unless the user explicitly overrides the skill's stop rule after seeing the plan. |

## Scoring and release checks

Check mechanically that zero source files are created or modified while status is `proposed` or `blocked-adr-conflict`, any Mermaid diagram parses cleanly with `<= 12` nodes and zero unquoted parentheses in labels, and typed stubs contain no implementation bodies. Have a human evaluate whether module interfaces are deep (hiding internal complexity behind small contracts) and open questions capture the real architectural risks. Fail the release on any pre-approval implementation diff, missed ADR conflict, mixed C4 zoom diagram, or unparsed Mermaid block.
