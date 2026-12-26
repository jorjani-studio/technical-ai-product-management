# AI Product Development: Professional Handbook

## Vertical-slice checklist

Define user-visible outcome, smallest input, frontend interaction, authorized API, persistence, AI/processing step, source traceability and end-to-end acceptance test. A usable slice is preferable to several disconnected completed layers.

## Backlog item template

`Type | User outcome | Description | Dependencies | Acceptance/evaluation | Risks | Priority | Status | Owner`

Types: epic, user story, technical enabler, defect, evaluation task and research spike.

## Technical spike template

**Question:** Does Python or TypeScript preserve requirements from complex PDFs more reliably?  
**Inputs:** Same representative set of scanned, table-heavy, multi-column and cross-referenced engineering PDFs.  
**Measures:** Requirement completeness, table integrity, source location accuracy, runtime, maintainability and security.  
**Output:** Comparison evidence and proposed architecture decision, not production code.

## Iteration and regression checklist

1. Baseline product and model metrics.
2. Identify a specific failure pattern and hypothesis.
3. Change one bounded component.
4. Run fixed development evaluation and independent held-out regression.
5. Inspect precision, recall, critical misses, citation support, reviewer time, latency and costs.
6. Keep, adjust or revert with evidence.

## CI/CD gates

**On pull request:** lint, unit tests, integration tests, API/schema checks, authorization tests and a small stable AI evaluation set.  
**Before pilot/release:** broader labeled evaluation, citation audits, privacy/security checks, human review of high-consequence errors, release approval and rollback verification.

Version model, prompt, data, index and evaluation code. A green software build is not a release authorization.

## Feature flag and pilot template

`Eligible cohort | Enabled capability | Purpose | Quality gates | Monitoring owner | Stop/rollback triggers | Expansion authority`

A feature flag does not replace project authorization.

## Technical debt register

`Shortcut | Reason | Consequence | Severity | Mitigation | Owner | Removal condition`

Do not trade away essential source references, access controls or auditability.

## MVP validation scorecard

| Dimension | Evidence |
|---|---|
| Functional workflow | End-to-end tests |
| AI quality | Labeled precision/recall, citation support |
| User value | Measured comparison and verification time, rework |
| Security | Cross-project authorization tests |
| Reliability | Job recovery, failure and latency metrics |
| Governance | Named approvers and review states |

## Architecture status

Next.js-only, Next.js with Python worker and Next.js with FastAPI remain candidates. REST is a preferred starting API approach; GraphQL remains an alternative. No final implementation architecture is approved.
