# Product Management Professional Handbook

## Discovery and problem definition

Ask for a recent concrete task, reconstruct the workflow, quantify consequences where evidence permits, identify alternatives and separate observed facts from hypotheses. Problem template: `[Role] doing [job] encounters [friction], leading to [impact]. Evidence: [source]. Unknowns: [gaps].`

## Segmentation and value

Identify users, buyers and approvers. An ideal customer profile (ICP) specifies workflow, frequency, problem severity, data availability, adoption barriers and purchasing capability. Value proposition: `For [user] who [problem], [product] enables [outcome] versus [alternative] by [difference].` Benefits remain hypotheses until measured.

## Strategy, roadmap and backlog

Vision describes desired future; strategy selects customers, differentiated value and exclusions; roadmap orders outcome bets; backlog tracks implementation work. Roadmaps need no fixed dates.

## RICE and dependencies

`RICE = Reach × Impact × Confidence / Effort`. Use consistent reach/effort units and explicit scoring assumptions. Dependency, risk and minimum end-to-end value can override numeric rank. An extraction feature and comparison capability may be a better MVP than extraction and polished reports.

## Prototype, PoC and MVP

Prototype explores an interaction; PoC checks technical feasibility; MVP tests real user value with a minimal complete workflow. For AI, specify labeled evaluation cases, review controls, source traceability, privacy, quality gates and rollback before controlled release.

## AI quality metrics

`Precision = TP/(TP+FP)` asks how many reported matches are correct. `Recall = TP/(TP+FN)` asks how many real matches were found. `F1 = 2PR/(P+R)` balances both. Example: 200 real matches, 150 found gives 75% recall. If 30 false matches were also reported, precision is 150/180 = 83.3% and F1 is approximately 78.9%. These figures are illustrative.

Measure user value separately: verified review time, rework and task success. Acceptance rate alone is not accuracy.

## PRD template

Problem and evidence; users; value hypothesis; measurable outcome; functional requirements; non-functional requirements; constraints; MVP scope and exclusions; dependencies; risks; acceptance criteria; evaluation plan; open decisions.

## User story and acceptance

`As a [role], I want [capability], so that [benefit].` Acceptance criteria should describe observable results. For AI, link performance thresholds to a defined labeled test set. Definition of Done includes cross-cutting testing and quality practices.

## Risk and stakeholder decisions

Record risk, likelihood, impact, evidence, mitigation, detection, owner, release gate and uncertainty. For stakeholder requests, document options, customer impact, effort, security/quality consequences and decision authority. A pilot must not bypass minimum safety or quality criteria.

## Lifecycle and model changes

Version model, prompt, retrieval, datasets and software. Re-run regression tests on changes, compare precision/recall/citation validity, latency and cost, and keep rollback capability. Discovery and evaluation continue after launch.

## Short glossary

- **Output:** delivered feature or artifact.
- **Outcome:** user or business improvement.
- **RAG:** generation informed by retrieved source material.
- **False positive:** reported match that is not real.
- **False negative:** real match that was missed.
- **Groundedness:** whether claims have supporting evidence.
- **Human-in-the-loop:** human verification or control in the workflow.

## Suggested references

Marty Cagan, *Inspired*; Teresa Torres, *Continuous Discovery Habits*; Atlassian Agile Coach; NIST AI Risk Management Framework. These are suggested resources, not completed coursework.
