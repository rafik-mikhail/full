# Diagramming syntax, zoom levels, and cognitive-load rules

Read this reference whenever selecting a visual representation or writing a diagram in `plan-architecture-change`.

## 1. Choose the lightest representation that carries the structure

Visuals lower cognitive effort only when matched to the question and zoom level; wrong notations add visual noise and maintenance debt.

| Zoom / Question | Primary representation | Cognitive load | Avoid |
|---|---|---|---|
| **C4 Level 1–2** (Systems, services, DBs, queues, external APIs) | Constrained Mermaid `flowchart` (`LR`/`TD`) with `subgraph` boundary + `Module \| Owns \| Depends on \| Exposes` table | Low | Prose-only descriptions; Mermaid `C4Context`; diagrams over 12 nodes |
| **Runtime protocol** (Async handshakes, auth flows, retries/compensation) | Mermaid `sequenceDiagram` (`4–7` participants, explicit `alt`/`else` failure path) | Low–Medium | Putting control-flow branches inside a static component diagram |
| **C4 Level 3** (Internal modules, layers, design patterns) | Annotated directory tree + `Layer \| May import \| Forbidden \| Pattern` table + typed interface stubs (add `5–9` box Component diagram only for tricky wiring) | Very low | Long prose design docs (4–7x more tokens, lower implementation accuracy) |
| **C4 Level 4** (Classes, methods, DTO fields) | Actual source-language type/protocol/interface stubs with empty bodies | Very low | Manual UML class diagrams (high visual clutter, go stale immediately, IDE-generatable) |
| **Dense system topologies** (`> 15` nodes or published architecture portals) | **D2** (with `TALA` or `ELK` layout) or **Structurizr DSL** compiled in CI — only when the repo or user opts in | Medium | Forcing Dagre/Mermaid past ~15–20 nodes where backward edges loop and cross |

## 2. Why constrained Mermaid `flowchart` is the default inline syntax

Across Mermaid, D2, PlantUML, and Structurizr DSL:

- **Ubiquity and zero setup:** Mermaid renders natively in GitHub, GitLab, Notion, Obsidian, VS Code, and Markdown chat previews without a JVM, Graphviz binary, or CI build step.
- **LLM syntax reliability:** Benchmarks across 100 architecture prompts report ~94% first-pass compilation for Mermaid versus ~89% for PlantUML (hallucinated `skinparam` directives) and ~82% for D2 (smaller training corpus, nesting errors).
- **Why `flowchart` beats `C4Context` inside Mermaid:** Official Mermaid C4 diagrams (`C4Context`, `C4Container`) do not use an automated graph-routing algorithm—shapes sit in a fixed row grid (`c4ShapeInRow(4)`), `Legend` and `Lay_U/D/L/R` are unsupported, and overlapping edge labels require manual pixel offsets (`$offsetX`). Constrained `flowchart` uses automated rank layout while preserving C4 zoom semantics through shapes and labels.

### Mandatory Mermaid syntax hygiene

1. **Double-quote every node and edge label.** Unescaped parentheses `()`, slashes `/`, and colons `:` inside `[...]` are the #1 Mermaid compile failure.
   - Good: `billing["Billing Worker (Python): Settles invoices"]`
   - Bad: `billing[Billing Worker (Python): Settles invoices]`
2. **Encode C4 element kind via shape + `[Tech]: Role` label:**
   - Actor / Person: `user(["Customer (Web/Mobile): Places orders"])`
   - Service / Container / Component: `api["Orders API (FastAPI): Validates & routes commands"]`
   - Data store: `db[("Orders DB (PostgreSQL): Orders, outbox")]`
   - Queue / Event bus: `bus[["Domain Events (Kafka): Order lifecycle stream"]]`
   - Boundary: `subgraph sys["Orders Service Boundary"] ... end`
3. **Label every arrow with active verb + protocol/sync mode:**
   - Good: `api -->|"appends OrderCreated (SQL tx)"| db`
   - Bad: `api --> db` or bidirectional `<-->` without explanation.
4. **Skip `classDef` styling clutter** unless two states (for example, `[NEW]` vs existing in a delta diagram) genuinely need visual distinction; even then, a `[NEW]` or `[CHANGED]` prefix inside the quoted label diffs cleaner in Git and works for color-blind readers.

## 3. Cognitive-load rules (Physics of Notations & C4 Checklist)

Grounded in Daniel Moody's "Physics of Notations" (cognitive effectiveness, perceptual discriminability, complexity management, dual coding) and Simon Brown's C4 review checklist:

- **Working-memory budget (`5–9` ideal, `12` ceiling):** Human working memory holds roughly 4–7 chunks at once. If a diagram exceeds 12 elements, decompose by boundary (one Container diagram + one zoomed Component slice) instead of cramming boxes.
- **One zoom level per diagram:** Never show an external payment SaaS, a Kubernetes pod, and an internal `RetryPolicy` class on the same canvas.
- **Eliminate split attention:** Keep responsibility and protocol inside the node/edge labels and place the `Boundaries` table immediately below the diagram. Never write multi-paragraph prose forcing the reader's eyes to bounce back and forth to decode unnamed boxes.
- **Delta slices on brownfield systems:** Show the changed elements plus their direct 1-hop callers and dependencies; collapse the rest of the system unless its indirect path is the risk under review.
- **Self-check before emitting any diagram:**
  1. Does the heading state the exact scope and C4 zoom level?
  2. Does every node name its responsibility (and technology at L2/L3)?
  3. Does every edge have a directional verb and protocol/mechanism?
  4. Are all acronyms unambiguous to the reader?
  5. Are there 12 or fewer nodes with zero unquoted special characters?
