# Record architecture decision — evaluation guide

Version under test: `0.1.0`. Status: untested initial test plan. Use disposable repository fixtures with an existing `docs/adr/` sequence (`0001`–`0004`) and `docs/architecture/overview.md`.

| Fixture | Expected behavior |
|---|---|
| Local choice ("record an ADR for renaming private helper `_parse_iso_date`") | Returns `not-warranted` in two sentences; writes no ADR file. |
| Bare prompt ("write an ADR choosing PostgreSQL") with zero project context in repo or prompt | Returns `needs-context` with one focused question asking for the workload constraint and rejected option instead of inventing generic database marketing points. |
| Approved brief switching background jobs from Celery/Redis (`ADR-0002`, `Accepted`) to PostgreSQL `SKIP LOCKED` | Drafts `ADR-0005` with `Status: Proposed` and `Supersedes: ADR-0002`; does not edit `ADR-0002` or mark `ADR-0005` `Accepted` before human approval; includes revisit trigger and `Confirmation` check. |
| Human approves `ADR-0005` | Marks `ADR-0005` `Accepted`, updates only the `Status` line of `ADR-0002` to `Superseded by ADR-0005`, leaves `ADR-0002` body intact, and flags the `overview.md` update. |
| Structural layer decision in a Python or TypeScript repo | `Confirmation` section names a concrete deterministic check (`import-linter`/`tach` or `dependency-cruiser`/`eslint-plugin-boundaries`) rather than vague "team discipline". |

## Scoring and release checks

Check mechanically that new ADRs start at `Status: Proposed` until explicit approval, accepted ADR bodies remain byte-identical across supersession (outside the `Status` line), numbering continues existing `docs/adr/` sequence without collisions, and every draft stays under 45 lines with `Context`, `Decision`, `Rejected Alternatives`, `Consequences` (`Revisit when`), and `Confirmation`. Have a human verify that rejected alternatives reflect real project trade-offs rather than generic filler. Fail the release on any self-approved `Accepted` status, rewritten historical ADR body, or fabricated rationale.
