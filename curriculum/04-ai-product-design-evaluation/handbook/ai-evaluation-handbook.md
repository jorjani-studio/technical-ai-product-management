# AI Product Design and Evaluation: Professional Handbook

## UX and human oversight checklist

Label AI findings **proposed**, display exact source passages, document revisions and important differences. Provide approve/reject/correct/unresolved actions. Require authorized review for consequential obligations. Test whether reviewers detect inserted errors. Use risk-based review rather than arbitrary model confidence cutoffs.

## Evaluation dataset template

Each example should record `case_id`, `document_revision`, `requirement_a`, `requirement_b`, `reference_label`, `supporting_passages`, `guideline_version`, `reviewer_status`, `adjudication_status`, and `ambiguity_notes`. Keep a held-out test set separate from tuning examples.

## Metrics

- Precision = TP/(TP+FP), the share of reported matches that are correct.
- Recall = TP/(TP+FN), the share of genuine matches found.
- F1 = 2PR/(P+R), the harmonic mean.
- Example: TP=80, FP=20, FN=10, TN=90 gives precision 80%, recall 88.9%, F1 84.2%.
- Evaluate retrieval recall@K, citation support, groundedness, completeness and source versioning separately.

All figures are hypothetical; no thresholds have been approved.

## Error analysis record

`Case | Expected | Actual | Source evidence | Stage | Severity | Root-cause hypothesis | Corrective action | Owner | Retest`

Trace ingestion, storage, retrieval, LLM interpretation, citation mapping and review independently.

## Release gate record

`Gate | Metric/test | Evaluation set | Threshold | Approver | Result | Evidence | Decision`

Gates must cover authorization, confidential data, extraction completeness, retrieval, interpretation, citation support, human oversight, reliability and incident response. Critical security failures block release regardless of model scores.

## Monitoring

Track quality on newly labeled samples by document type, citation support, corrections, review time, processing failures, p95 latency, token costs and cost per completed reviewed task. Version model, prompt, index and dataset. Define rollback conditions.

## Governance

Identify product owner, domain reviewer, security approver, residual-risk authority, incident owner and retention obligations. AI suggestions are not human-approved conclusions.

## References

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Microsoft Responsible AI](https://www.microsoft.com/ai/responsible-ai)
