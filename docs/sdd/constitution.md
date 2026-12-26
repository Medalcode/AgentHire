# AgentHire Constitution

> **Status:** Active  
> **Scope:** Entire repository (backend, database, connectors, n8n, browser automation, dashboard, prompts)

This constitution defines the non-negotiable engineering and product principles for **AgentHire**. Every specification (`spec.md`), technical plan (`plan.md`), task list (`tasks.md`), and code change must comply with these rules.

## 1. Evidence Before Change (Core Principle)
- Every claim about a candidate's skills, experience, education, or achievements **must trace back to structured evidence** in the Candidate Knowledge Base (KB).
- Raw `templates/cv-master.json` is legacy baseline input, not the long-term source of truth for matching or document generation.

## 2. No Fabrication Principle
- AgentHire **must never invent, exaggerate, or infer unsupported candidate claims**.
- If a job requirement has no backing evidence in the KB, it must be classified as a `GAP` — never hidden or fabricated.

## 3. Clear LLM vs. Deterministic Boundaries
- **LLMs are permitted for:**
  - Extracting structured entities from unstructured text (e.g., `JobRequirement`s from raw job descriptions).
  - Refining wording, tone, and formatting of already-selected, evidence-backed content.
- **LLMs are prohibited from:**
  - Deciding whether a candidate satisfies a requirement without structured evidence lookup.
  - Producing opaque, arbitrary match scores not derived mathematically from `MatchResult`s.
  - Silently modifying factual candidate data.

## 4. Human-in-the-Loop
- Generated documents (CVs, cover letters) and final job applications require human review and approval before irreversible submission.
- Automation assists the candidate; it does not submit unreviewed applications autonomously.

## 5. Provenance, Auditability & Versioning
- Extracted requirements must preserve `raw_text` and track `extractor_version` so pipelines can be re-run safely without losing source data.
- Schema changes must go through versioned SQL migrations in `database/migrations/`.

## 6. Security & Privacy
- Never commit secrets, `.env` files, cookies, tokens, or personal credentials.
- Candidate data and portal sessions must be handled with least-privilege access and minimal exposure.

## 7. Spec-Driven Delivery & Verification
- No non-trivial feature or refactor begins without an approved spec (and plan/tasks for multi-step changes).
- Changes must include appropriate tests (`pytest` for backend/models/connectors/parsers) aligned with `10-testing-strategy.md`.
- Every PR or commit that changes behavior should keep `docs/sdd/` consistent with the actual implementation.
