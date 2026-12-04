# Notes: Plan architecture change

## Gotchas

- **Code-like skeletons beat prose at the software layer.** Golatkar et al. ("Skeleton Coding", 2026) showed across SCBench, SDDBench, and ProgramBench that prose architecture documents expanded input tokens by 4–7x while underperforming code-like skeletons (directory structure, typed function/interface stubs, concise local contracts, and EARS global invariants), which cut relative test-error rates by 48.4% and reduced code erosion by 24.7%.
- **Over-detailed contracts backfire.** The same study found that stuffing verbose preconditions/docstrings onto every helper degraded pass rates, especially on smaller models. Keep contracts restricted to module-boundary ports and cross-module invariants.
- **Routine edits must bypass spec ceremony.** Empirical field studies of spec-driven development ("Spec-Driven Development as Prescribed and as Practiced", 2026; Marmelab, 2025) show heavy specs on small bug fixes create double-review fatigue (for example, 1,300 lines of Markdown for a simple UI field), causing humans to rubber-stamp both spec and code. Gate 0 skips briefs when boundaries and contracts do not change.
- **Specify Layer-1 invariants before vertical slices.** "The Spec Growth Engine" (2026) demonstrates that deferring cross-cutting boundaries (persistence, auth/trust, external integrations, error taxonomy) until a late feature needs them causes early slices to hardcode shortcuts that are expensive to unwind.
- **Never mix C4 zoom levels in one diagram.** Combining external SaaS boxes, databases, and internal classes violates working-memory limits and creates spaghetti routing in Dagre. Approve `system` zoom first, then zoom into `software` skeletons.

## Areas for improvement

- Add language-specific stub idioms (TypeScript `interface` + branded types, Go small consumer-side interfaces, Rust traits + error enums, Java/Kotlin sealed interfaces).
- Add an optional protocol/sequence-brief template dedicated to distributed sagas and concurrency races.

## Sources

- [Golatkar et al. (AWS Agentic AI, 2026), "Skeleton Coding: Program Structure as a Specification for Agents"](https://arxiv.org/html/2610.38214): empirical comparison of prose designs, function stubs, local contracts, and EARS global invariants.
- [The Spec Growth Engine (2026)](https://arxiv.org/html/2606.27045): Layer-1 invariants, contract/design separation, Spine context scoping, and blast-radius governance gates.
- [Spec-Driven Development as Prescribed and as Practiced (2026)](https://arxiv.org/pdf/2608.25202): empirical practitioner study on spec decay, implementation detail trade-offs, and selective use by task complexity.
- [Moody (IEEE TSE 2009), "The 'Physics' of Notations"](https://dl.acm.org/doi/10.1109/tse.2009.67): cognitive effectiveness, complexity management, perceptual discriminability, and dual coding in software diagrams.
- [C4 Model — Diagrams & Checklist](https://c4model.com/diagrams): Context, Container, Component, and why Level 4 Code diagrams should not be hand-maintained.
- [Mermaid vs D2 vs PlantUML 2026 Benchmarks](https://msinformationtech.blogspot.com/2026/10/benchmarking-mermaid-d2-and-plantuml.html) and [QueryDiagramEval (ACL WNUT 2026)](https://aclanthology.org/2026.wnut-1.18/): LLM syntax compilation rates and diagram topology fidelity.
