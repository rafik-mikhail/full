# Notes: Record architecture decision

## Gotchas

- **LLMs mimic ADR formatting well but pad rationale when context is thin.** Dhar et al. ("Can LLMs Generate Architectural Design Decisions?", ICSA 2024) found frontier models match ADR Markdown structure (`BERTScore 0.849`) yet invent generic textbook justifications ("Python has Pandas, TensorFlow, and Flask") when given short prompts without project-specific forces. Require real constraints and ask one clarifying question when rationale is missing.
- **Separate immutable "why" from living "what is".** Editing accepted ADRs in place erases why constraints existed; letting agents read superseded change logs as active instructions causes contradictions ("Spec-Driven Development as Prescribed and as Practiced", 2026). Keep `docs/architecture/overview.md` for present state and mark old ADRs clearly as `Superseded by ADR-XXXX`.
- **An ADR without a `Confirmation` hook decays silently.** "ContextCov" (2026) and "Agents Out of Bounds" (2026) show passive prose directives still permit architectural violations in ~33% of tasks across production commits. Adding MADR 4.0's `Confirmation` section forces every structural ADR to name the linter rule, fitness test, or PR check that enforces it.
- **Include revisit triggers.** Recording quantitative or structural conditions under `Revisit when` ("sustained >500 events/s") prevents teams from either clinging to outgrown decisions as dogma or re-arguing settled decisions prematurely.

## Areas for improvement

- Add an ADR index generator (`docs/adr/README.md` table grouped by `Accepted` vs `Superseded`) so agents scan 20 lines instead of opening 100 files.
- Add ready-to-copy rule snippets for `import-linter`, `tach`, `dependency-cruiser`, and `ArchUnit` when the user approves generating the fitness test alongside the ADR.

## Sources

- [Nygard (2011), "Documenting Architecture Decisions"](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) and [ADR Templates Catalog](https://adr.github.io/adr-templates/): Nygard, MADR, and Y-statement structures.
- [MADR 4.0 Specification](https://adr.github.io/madr/): lightweight decision structure and the `Confirmation` compliance field.
- [Dhar, Vaidhyanathan, and Varma (IEEE ICSA 2024), "Can LLMs Generate Architectural Design Decisions?"](https://arxiv.org/html/2403.01709v1): empirical evaluation of zero-shot and few-shot LLM ADR generation and human-in-the-loop requirements.
- [ContextCov (2026)](https://arxiv.org/html/2603.00822v2): 67.0% passive `AGENTS.md` compliance vs 88.3% with executable checks (and 100% elimination of deterministic architectural violations).
- [Ford, Parsons, and Kua, "Building Evolutionary Architectures" / Fitness Functions](https://sazardev.github.io/software-architecture/en/docs/fitness-functions/): encoding architectural characteristics as automated tests.
