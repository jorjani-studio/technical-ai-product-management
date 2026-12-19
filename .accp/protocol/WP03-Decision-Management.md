# WP03 — Decision management

R03 records choices that govern project direction, scope, requirements, architecture, acceptance, authority, risk and consequential tradeoffs. Record decisions as they occur, not only at session end. Routine execution within an authorized boundary need not create a new decision record.

## Decision authority

The owner or explicitly delegated role approves consequential changes. An agent may propose and document choices, perform routine authorized work and execute provisional implementation for review when authorized. Ability to write a repository is not approval authority. Do not infer acceptance from silence, execution, a commit or a successful test. A response such as "ok" can reasonably accept a clearly presented proposal; record the exact scope/context and clarify if consequential ambiguity remains. A directive to continue without review delegates execution, not unlimited acceptance of future design decisions.

## Required model

| Field | Meaning |
|---|---|
| ID | Stable project-scoped identifier, retain across status transitions |
| Subject and scope | What question/change is governed, affected work and boundaries |
| Decision / options | Actual choice or proposal and material alternatives where useful |
| State | Proposed, approved, rejected, withdrawn, superseded; deferred review is proposed with a review note |
| Authority | Actual person/role authorized; proposer identified if relevant |
| Effective date/context | Date and approval source or explicit delegation reference |
| Rationale and evidence | Why and what facts/constraints support it, including uncertainties |
| Impact and links | Affected records/work, follow-up or replacement decision where applicable |

A rejected or withdrawn option stays traceable. A decision changing an approved choice receives a new ID or explicit revision with a link to the superseded record; don't recycle IDs. Capture distinct approvals at the correct scope. Record the owner's new direction in R03 and immediately reconcile affected R01/R02/R04/R05 records, or note unresolved integration. Do not mark a proposal as approved because a candidate uses it.

## Lifecycle

- Propose: frame problem, option/recommendation, impact, evidence and decision authority.
- Review: ask only when missing owner judgment, authorization, consequential ambiguity or conflict; routine work proceeds under existing boundaries. An owner may request all review at the end; mark items as candidate, track review queue and avoid irreversible or external changes not authorized.
- Approve/reject/withdraw: capture basis and actor/date; distinguish approval of direction from release, deployment, contract, purchase, or deliverable acceptance.
- Implement: link activity/outcome and any validation; decision status does not prove a result.
- Revisit/supersede: retain history and affected links; resolve inconsistent current decisions before material execution or explicitly defer and constrain work.

## Examples

A prototype may be implemented under a delegated candidate scope while the architecture decision remains proposed. A user approving "proceed" after a precise set of proposals may authorize that set; nothing implies unrelated future proposals are approved. If a new instruction conflicts with a recorded decision, follow the actual authorized current direction, record supersession or unresolved conflict, and update affected records.

Acceptance: a fresh agent can distinguish governing decisions, proposed options, temporary assumptions, evidence and delegated actions without interpreting the transcript.

## Natural-language and batch authorization
Accept natural-language and batch approvals where the referenced set and scope are unambiguous; no formal commands, templates or ID memorization required. Link the actual instruction and affected decision IDs. Delegated authority permits routine execution of the bounded set without repeated approval; do not reopen an approved decision unless evidence, risk, scope or circumstances materially changes. Challenge assumptions proactively, but distinguish proposed improvements from authorized changes. For revisions, assess affected activities, deliverables, dependencies, governing decisions and downstream commitments; record and reconcile impacts or mark unresolved integration. Approval of a reviewed design does not authorize a separate release, external action or pilot without applicable authority.
