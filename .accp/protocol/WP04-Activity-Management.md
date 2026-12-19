# WP04 — Activity management

The protocol needs resumable work, not a second project management system. R04 maps to the actual work records. R05 points to current work; it does not duplicate the plan, backlog, decision register or detailed deliverables.

## Activity record and granularity

Use stable activity IDs or native references and outcomes that can be meaningfully resumed, accepted or transferred. Split work when outcome, authority, dependency or recoverability changes; do not create a task for every chat message. A single small project can manage its work in one plan. Multiple concurrent workstreams may have explicit separate pointers.

Minimum: ID/link, intended outcome, state, assigned writer/owner if applicable, acceptance condition/result reference, relevant decision/dependency/blocker, and next unfinished work if needed. Keep links to R06 outputs and R02 evidence. Preserve known constraints and partial completion.

| State | Meaning and transition condition |
|---|---|
| Planned | Outcome identified; not executing |
| Ready | Necessary context/authority/dependencies available; next action known |
| Active | Authorized actor is performing the work |
| Blocked | Cannot safely proceed; reason, owner/decision or prerequisite and recovery action recorded |
| Review | Output or increment produced; pending validation or required approval |
| Done | Defined outcome and applicable checks/acceptance met; evidence linked; durable publication verified |
| Cancelled | Explicit authorized cancellation or replaced outcome; reason retained |

A partially complete activity stays active, blocked or in review. Use a subactivity or checkpoint for accepted partial increments; do not label all work complete. A candidate deliverable can be a completed production task while release/approval remains a separate uncompleted outcome; label that distinction clearly.

## Working sequence

1. Read the current activity pointer; verify latest applicable records and dependency state.
2. Confirm what constitutes a finished bounded unit and whether authority is sufficient.
3. Work and capture material facts/decisions/outcomes at their canonical sources during execution.
4. Validate the outcome against acceptance conditions; distinguish performed, verified, accepted and durably published.
5. Update the activity and recovery pointer as one coherent change when possible. If work cannot safely continue, record the blocker and recovery action. Record actual next action, not a vague "continue project."
6. Checkpoint the coherent change; do not claim completion when publication is unknown. In a local draft, completion is tentative until the commit is verified on the authorized continuation line.

## Example

Work WP02 is "produce knowledge management protocol with capture and provenance rules." A completed draft can satisfy that production activity; owner approval of the rules may still be pending. A separate follow-up "review and accept the protocol" remains open. A checkpoint references the actual document, relevant proposed decisions and next work. No second copy of the document is required in the status record.

Acceptance: fresh agent knows what was expected, what is done with evidence, what is incomplete, what blocks the work, and which action to take next.

## Capability and delegated execution
Before substantial activity assess the [minimum sufficient model and effort](Resource-Optimization.md), recommend a change when material, and use acceptance checks to protect quality. Proceed through delegated bounded work without repeatedly pausing for routine approvals; report consequential blockers and propose improvements. No mandatory capability field for trivial tasks.
