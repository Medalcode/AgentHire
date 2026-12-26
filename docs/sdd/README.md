# Spec-Driven Development (SDD) — AgentHire

This directory is the single source of truth for AgentHire's product direction, architecture, domain specifications, and feature delivery workflow.

## SDD Workflow

Every non-trivial change follows this cycle:

```text
Constitution → Spec → Plan → Tasks → Implement → Verify
```

1. **Constitution** ([constitution.md](./constitution.md)): Non-negotiable principles and architectural boundaries.
2. **Spec** (`spec.md`): What and why — user value, domain contract, acceptance criteria, edge cases, LLM boundaries.
3. **Plan** (`plan.md`): How — technical design, affected modules, DB migrations, API contracts, risks.
4. **Tasks** (`tasks.md`): Ordered, verifiable implementation checklist.
5. **Implement**: Write minimal, focused code strictly matching the spec and plan.
6. **Verify**: Run tests, check acceptance criteria, and update specs if reality changed.

## Templates

Use the templates in [`./templates/`](./templates/) when starting a new feature or phase:

- [spec.template.md](./templates/spec.template.md)
- [plan.template.md](./templates/plan.template.md)
- [tasks.template.md](./templates/tasks.template.md)

For new feature work, create a folder under `docs/sdd/features/<NNN-feature-name>/` containing `spec.md`, `plan.md`, and `tasks.md`.

## Core Specifications Index

| Doc | Topic | Status |
| :--- | :--- | :--- |
| [constitution.md](./constitution.md) | Non-negotiable principles & LLM boundaries | Active |
| [00-baseline.md](./00-baseline.md) | Current system baseline (Actual / Partial / Risks) | Active |
| [01-product-direction.md](./01-product-direction.md) | Vision, target flow, core principle | Active |
| [02-current-architecture.md](./02-current-architecture.md) | Current architecture overview | Active |
| [03-domain-model.md](./03-domain-model.md) | Core domain entities and relationships | Active |
| [04-candidate-knowledge-base.md](./04-candidate-knowledge-base.md) | Candidate Knowledge Base (Phase 1) | Spec defined |
| [05-job-analysis-and-matching.md](./05-job-analysis-and-matching.md) | High-level job analysis & matching overview | Spec defined |
| [05-job-intelligence.md](./05-job-intelligence.md) | Detailed `JobRequirement` extraction spec (Phase 2) | Spec defined |
| [06-application-personalization.md](./06-application-personalization.md) | Deterministic CV/cover letter personalization (Phase 4) | Spec defined |
| [07-human-in-the-loop.md](./07-human-in-the-loop.md) | Human review & approval flows (Phase 5) | Spec defined |
| [08-linkedin-integration.md](./08-linkedin-integration.md) | LinkedIn ingestion & connector stability (Phase 7) | Spec defined |
| [09-security-and-privacy.md](./09-security-and-privacy.md) | Security, privacy & credential handling | Active |
| [10-testing-strategy.md](./10-testing-strategy.md) | Testing layers and verification rules | Active |
| [11-roadmap.md](./11-roadmap.md) | Phased implementation roadmap (Phases 1–8) | Active |

> **Note:** Both `05-job-analysis-and-matching.md` and `05-job-intelligence.md` are retained intentionally: the first gives the high-level matching flow and explicitly delegates detailed extraction rules to the second.
