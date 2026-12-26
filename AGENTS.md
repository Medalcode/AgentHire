# AgentHire — Agent & Developer Guidelines (SDD)

This repository follows **Spec-Driven Development (SDD)**.

## Mandatory Rules

1. **Read the constitution first:** [`docs/sdd/constitution.md`](./docs/sdd/constitution.md).
2. **Evidence Before Change / No Fabrication:** Never invent candidate data or bypass evidence traceability.
3. **Respect LLM vs. Deterministic boundaries:** LLMs extract structure and refine phrasing; deterministic code owns matching, scoring, and evidence validation.
4. **Spec before code:** For any new feature, schema change, or non-trivial refactor, check or create its spec under `docs/sdd/` (`docs/sdd/features/<NNN-feature-name>/` using `docs/sdd/templates/`) before editing production code.
5. **Versioned migrations:** All DB schema changes go in `database/migrations/` sequentially.
6. **Verify changes:** Run relevant tests (`pytest`) and keep `docs/sdd/` aligned with the actual implementation.
7. **Security:** Never commit `.env`, secrets, tokens, or personal credentials.

## Quick Reference
- SDD Index & Workflow: [`docs/sdd/README.md`](./docs/sdd/README.md)
- Roadmap: [`docs/sdd/11-roadmap.md`](./docs/sdd/11-roadmap.md)
- Testing Strategy: [`docs/sdd/10-testing-strategy.md`](./docs/sdd/10-testing-strategy.md)
