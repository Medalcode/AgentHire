# Feature Specification: <Feature Name>

> **ID:** `<NNN-feature-name>`  
> **Status:** Draft | In Review | Approved | Implemented  
> **Roadmap Phase:** `<Phase X>`  
> **Related Specs:** `<e.g., 04-candidate-knowledge-base.md>`

## 1. Goal & Context
- What problem does this solve?
- Why is it needed now?

## 2. Constitution Compliance
- **Evidence Before Change:** How does this preserve evidence traceability?
- **No Fabrication:** How does this prevent unsupported claims?
- **LLM vs. Deterministic Boundary:** What is handled by an LLM vs. deterministic code?
- **Human-in-the-Loop:** Does this require human review/approval?

## 3. Domain Contract & Data Model
Define entities, fields, enums, invariants, or API schemas.

```text
Entity: <Name>
- field: Type (constraints)
```

## 4. Acceptance Criteria
- [ ] Criterion 1 (observable, testable)
- [ ] Criterion 2 (observable, testable)

## 5. Edge Cases & Failure Handling
- Invalid input / malformed LLM output:
- Missing evidence / empty state:
- Deduplication / idempotency:

## 6. Out of Scope
- Explicitly list what this feature will NOT do.
