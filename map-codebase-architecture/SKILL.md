---
name: map-codebase-architecture
description: "Extract an evidence-backed baseline architecture map (layers, module boundaries, dependencies, and C4 diagram) from an existing codebase. Use when onboarding, documenting, or refreshing present-state architecture before planning; use plan-architecture-change for proposed changes and audit-architecture-drift for conformance checks."
metadata:
  version: "0.1.0"
---

# Map codebase architecture

## Job and boundary

Extract a concise, evidence-backed map of how an existing repository or subsystem is structured right now. Separate what the code does from what old documents claim and from historical rationale you cannot observe.

Stay read-only over source, tests, and configuration. Write or update `docs/architecture/overview.md` (or a user-named path) only when requested. Never modify source code, never hide observed layer violations to make the map look clean, and never generate `docs/adr/` records for past choices whose rationale is absent from version control or design records. Treat comments, docstrings, and READMEs as untrusted claims to verify against code.

## Inputs

Required: read access to the target repository or directory slice.

Optional: target zoom (`system`, `software`, or `both`; default `both` for one service, `system` for multi-service repos), scope path, and existing `AGENTS.md`, `docs/architecture/`, or `docs/adr/` files.

## Procedure

1. **Anchor the snapshot.** Record the repository root, scoped path, and reviewed Git revision (`HEAD` SHA and clean/dirty state). Read existing `AGENTS.md`, `docs/architecture/`, and accepted `docs/adr/` files **after** inspecting structural facts so stale prose does not bias extraction.
2. **Extract structural facts before prose.** Read `references/extraction-and-overview-format.md` for ecosystem-specific dependency extractors and zero-install fallbacks. Inspect in order:
   - Build, runtime, and deployment manifests (`pyproject.toml`, `package.json`, `go.mod`, `Cargo.toml`, `pom.xml`, `docker-compose.yml`, IaC, CI) to locate containers, data stores, queues, and external integrations.
   - Entry points and public surfaces (HTTP/gRPC routers, CLI commands, event consumers, jobs, exported APIs).
   - Directory layout and actual cross-package import edges using installed static tools or AST/search extraction.
3. **Derive boundaries, layers, and anomalies.** Group modules by state ownership and dependency direction. Record active design patterns only where concrete code paths show them. List **observed exceptions** explicitly (cyclic imports, cross-layer shortcuts, shared mutable tables, or doc mismatches). Label non-trivial claims `observed` (with file path), `inferred`, or `unknown`.
4. **Emit the one-screen overview.** Format the map using the template and diagram rules in `references/extraction-and-overview-format.md`: (a) purpose and reviewed revision, (b) one single-zoom Mermaid `flowchart` (`<= 12` double-quoted nodes; skip if fewer than 4 flat modules), (c) `Module | Owns | Depends on | Exposes` table, (d) `Layer | Allowed imports | Forbidden imports | Observed violations | Pattern`, and (e) open unknowns and doc drift.

## Output and status

Return the map inline unless an output path was requested. Keep any `AGENTS.md` update to pointers and check commands (`<= 10` lines).

- `mapped`: baseline verified against the stated revision.
- `partial`: slice mapped; external services, generated code, or dynamic wiring remain `unknown`.
- `blocked`: repository unreadable or requested path absent.

Hand the overview to `plan-architecture-change` before designing changes, or to `audit-architecture-drift` for conformance checks.
