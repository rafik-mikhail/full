# Notes: Audit architecture drift

## Gotchas

- **Never let the builder be the sole reviewer.** When the same agent session writes the spec, implementation, and review, a single flawed assumption propagates silently across all three ("Principal Drift in Practice", O'Reilly 2026; "Spec-Driven Development as Prescribed and as Practiced", 2026). Always run `audit-architecture-drift` in a fresh context or isolated read-only subagent.
- **Unanchored LLM reflection performs worse than deterministic checks.** "ContextCov" (2026) evaluated 300 SWE-bench tasks and found that asking an LLM critic to review patches against `AGENTS.md` in natural language **lowered** clean compliance from 67.0% to 50.3% by introducing noisy, drifting critiques—whereas running deterministic AST/graph checks raised compliance to 88.3% and eliminated 100% of deterministic architectural violations. Always run static import/path extraction first and reserve model judgment for `shadow-duplication` warnings.
- **`AGENTS.md` prose alone does not stop drift at scale.** Yergattikar ("Agents Out of Bounds", ACL GroundLM 2026) analyzed 1,779 commits of a 10k-star production repository with explicit `AGENTS.md` layering rules and showed violations continued landing until backed by a deterministic CI gate (GyroCompass: 88.5% recall at 5.8% false-positive rate vs 57.7% recall / 42.3% false positives for naive regex).
- **Disagreement between code and docs does not automatically mean the code is wrong—or right.** "Spec-Driven Development as Prescribed and as Practiced" (2026) emphasizes that a drift check proves divergence, not whether the code broke an invariant or an intentional evolution forgot to update `overview.md`. Always present both resolution paths when intent is ambiguous, while blocking silent divergence.

## Areas for improvement

- Add a reusable zero-dependency CLI script (`check_boundaries.py`) reading a simple declarative rules table from `docs/architecture/overview.md` for repositories without ecosystem linters.
- Add SARIF or GitHub PR review-comment JSON output mode for CI integration.

## Sources

- [Yergattikar (ACL GroundLM 2026), "Agents Out of Bounds: A Taxonomy of Architectural Drift and a Deployment-Ready Guardrail Framework for LLM Coding Agents"](https://aclanthology.org/2026.groundlm-1.76/): empirical measurement of complexity (+42%), static warnings (+30%), and commit-level boundary violations despite `AGENTS.md`.
- [ContextCov (2026)](https://arxiv.org/html/2603.00822v2): empirical comparison of passive `AGENTS.md` (67.0%), pure LLM reflection (50.3%), and deterministic + semantic checks (88.3%).
- [The Spec Growth Engine (2026)](https://arxiv.org/html/2606.27045): Intent Graph vs Evidence Graph drift gates (hard blocking errors vs non-blocking warnings).
- [O'Reilly Radar (2026), "Principal Drift in Practice"](https://oreillyradar.substack.com/p/principal-drift-in-practice): risk-routed governance tiers and mandatory builder-versus-reviewer separation.
- [Sentinel (ACM 2026), "Autonomous Architectural Governance"](https://dl.acm.org/doi/10.1145/3786335.3813195): continuous commit-to-ADR drift detection across 120+ microservices.
