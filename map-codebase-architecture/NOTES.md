# Notes: Map codebase architecture

## Gotchas

- **Code shows present structure, never historical rationale.** Reverse-engineering studies show LLMs hallucinate plausible-sounding reasons ("Redis was chosen for sub-millisecond pub/sub") when asked why existing code looks the way it does. Keep `overview.md` strictly descriptive and reserve "why" for human-confirmed ADRs.
- **Read manifests and import graphs before old READMEs.** Stale prose in `README.md` or old wiki exports anchors the agent on obsolete boundaries; inspect entry points, manifests, and actual import edges first, then compare existing docs to flag drift.
- **Record observed layer violations instead of tidying them away.** Hiding one cross-layer shortcut in `overview.md` misleads later planning and causes `audit-architecture-drift` to misclassify legacy debt as new regressions.
- **Double-quote all Mermaid labels.** Unquoted parentheses such as `[Orders (FastAPI)]` are the single most common Mermaid parser error in LLM-generated flowcharts (`["Orders (FastAPI)"]` compiles cleanly).
- **Avoid Mermaid `C4Context` for baseline maps.** Official Mermaid C4 syntax lacks automated edge routing, legends, and `Lay_*` directional controls, placing boxes in a fixed 4-column grid; constrained `flowchart` with `subgraph` boundaries auto-layouts cleanly and renders natively on GitHub.

## Areas for improvement

- Add optional deterministic graph-export scripts (`JSON` edge lists) for large monorepos exceeding 50 packages.
- Add framework-specific route and dependency-injection extractors (FastAPI `Depends`, NestJS modules, Spring `@Configuration`, Django apps).

## Sources

- [Yergattikar (ACL GroundLM 2026), "Agents Out of Bounds: A Taxonomy of Architectural Drift and a Deployment-Ready Guardrail Framework for LLM Coding Agents"](https://aclanthology.org/2026.groundlm-1.76/): extracting a living architecture model from source at 0.95–1.0 precision/recall and serving it as planning-time context.
- [IEEE ICSA / Reverse-Engineering SADs with LLMs (2025)](https://ieeexplore.ieee.org/document/11273208/): combining static structural extraction with LLMs to avoid hallucinated component relationships.
- [Dhar, Vaidhyanathan, and Varma (ICSA 2024), "Can LLMs Generate Architectural Design Decisions?"](https://arxiv.org/html/2403.01709v1): limits of ungrounded rationale generation without explicit human decision context.
- [Mermaid Official C4 Syntax Documentation](https://mermaid.js.org/syntax/c4.html): layout and feature limitations of `C4Context` versus standard Dagre flowcharts.
- [C4 Model — Diagrams & Review Checklist](https://c4model.com/diagrams/checklist): zoom separation and element/relationship labeling standards.
