# Extraction commands and living overview format

Read this reference during Steps 2 and 4 of `map-codebase-architecture` to extract dependency edges reliably and format a low-cognitive-load `docs/architecture/overview.md`.

## 1. Static dependency extraction by ecosystem

Prefer installed static graph tools over reading every file into context. Run commands in read-only mode without modifying lockfiles or build outputs.

| Ecosystem | Preferred static extractor | Zero-install CLI fallback |
|---|---|---|
| Python | `tach report`, `lint-imports` (dry check), or `grimp` | `python3 -c` using stdlib `ast` to list `(module, imported_top_package)` pairs, or `rg "^(from|import) " <src>` |
| TypeScript / JS | `npx depcruise --output-type err-long <src>` or `madge --circular <src>` | `rg "(from ['\"]|require\(['\"])" <src>` |
| Go | `go list -f '{{.ImportPath}} -> {{join .Imports ", "}}' ./...` | `rg "^\s*\"[^\"]+\"" <src>` |
| Java / Kotlin | `jdeps -summary` on built jars or Gradle/Maven module graphs | `rg "^(package|import) " <src>` |
| Rust | `cargo metadata --no-deps --format-version 1` or `cargo modules dependencies` | `rg "^(mod|pub mod|use crate::)" <src>` |
| C# / .NET | `dotnet list reference` across `.csproj` files | `rg "<ProjectReference|^using " <src>` |

### Zero-dependency Python `ast` import scanner (example)

When mapping a Python package without third-party tools installed, extract internal cross-package edges in one pass:

```bash
python3 - <<'PY'
import ast, pathlib, collections
root = pathlib.Path("src")
edges = collections.Counter()
for path in root.rglob("*.py"):
    pkg = path.relative_to(root).parts[0]
    tree = ast.parse(path.read_text(errors="ignore"))
    for node in ast.walk(tree):
        target = None
        if isinstance(node, ast.Import):
            target = node.names[0].name.split(".")[0]
        elif isinstance(node, ast.ImportFrom) and node.level == 0 and node.module:
            target = node.module.split(".")[0]
        if target and (root / target).exists() and target != pkg:
            edges[(pkg, target)] += 1
for (src_pkg, dst_pkg), count in sorted(edges.items()):
    print(f"{src_pkg} -> {dst_pkg} ({count})")
PY
```

## 2. Diagram rules for baseline maps

Use a **constrained Mermaid `flowchart`** (`LR` or `TD`) aligned to **one** C4 zoom level rather than Mermaid's `C4Context`/`C4Container` keywords:

- Mermaid `flowchart` renders natively on GitHub, GitLab, VS Code, Notion, and Obsidian, uses automated Dagre rank layout, and hits ~94% first-pass LLM syntax validity when labels are quoted. Mermaid's `C4Context` uses a manual 4-per-row grid without automated edge routing or legend support.
- **Hard node cap:** 5–12 nodes per diagram. Above 12 nodes, split into one System/Container overview and a separate subsystem Component diagram rather than shrinking readability.
- **Always double-quote node and edge labels** so parentheses, slashes, and colons never break Mermaid parsing:
  - Service / module: `orders["Orders Service (FastAPI): Order lifecycle"]`
  - Database: `orders_db[("Orders DB (PostgreSQL): Orders, outbox")]`
  - Queue / broker: `bus[["Events Bus (Kafka): Domain events"]]`
  - External system: `stripe["Stripe API (External): Card settlement"]`
  - Edge with verb and protocol: `orders -->|"publishes OrderPlaced (Kafka)"| bus`
- **Never mix zoom levels:** do not put an external SaaS API, a PostgreSQL container, and an internal helper class inside the same diagram.

## 3. Evidence labels

| Label | Meaning | Allowed in `overview.md`? |
|---|---|---|
| `observed` | Directly backed by an inspected manifest, code path, import edge, or schema (`path:line`). | Yes — default for structural facts. |
| `inferred` | Generalized from a sample or naming convention when full dynamic/runtime wiring was not executed. | Yes, only if marked `[inferred]`. |
| `unknown` | Depends on external infra, runtime env vars, closed repos, or uninspected generated code. | List under **Open unknowns**, never as fact. |

Never infer historical **design rationale** ("chosen for horizontal scale") from code structure alone. Code shows present structure; rationale belongs only in human-confirmed ADRs.

## 4. Living `docs/architecture/overview.md` template

Keep the entire file scannable in under two minutes:

````markdown
# Architecture Overview

Reviewed snapshot: `<commit-sha>` (`clean` | `dirty`) — Scope: `<repo or path>`

## Purpose

<2–3 sentences stating what the system or subsystem does, its primary runtime entry points, and what sits outside its boundary.>

## Container / Component View (<choose one: C4 Level 2 Container | C4 Level 3 Component>)

```mermaid
flowchart LR
  subgraph boundary["<System or Service Name>"]
    api["API Layer (<Tech>): <Responsibility>"]
    core["Domain & Use Cases (<Tech>): <Responsibility>"]
    db[("<Primary Store> (<Tech>): <Owned data>")]
  end
  ext["<External System> (External): <Role>"]

  api -->|"invokes (<sync/async>)"| core
  core -->|"reads/writes (<driver/ORM>)"| db
  core -->|"calls (<HTTPS/gRPC>)"| ext
```

## Module Boundaries

| Module | Owns (state / domain) | Depends on | Exposes (public API / events) | Evidence |
|---|---|---|---|---|
| `<module>` | `<tables, entities, state>` | `<allowed internal/external deps>` | `<routes, interfaces, events>` | `observed` (`<path>`) |

## Layer Rules and Active Patterns

| Layer | Allowed imports | Forbidden imports | Observed violations | Pattern in use |
|---|---|---|---|---|
| `<layer>` | `<layers/stdlib>` | `<layers>` | `None` or `<file:line -> target>` | `<pattern>` |

## Enforcement Commands

- Boundary / lint check: `<exact command, or "None configured — candidate for import-linter / dependency-cruiser">`
- Accepted ADRs: `<path to docs/adr/ or "None present">`

## Open Unknowns and Doc Drift

- `<Missing runtime/infra context or mismatch with existing README/docs>`
````
