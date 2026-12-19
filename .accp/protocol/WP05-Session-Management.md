# WP05 — Session and checkpoint management

## Session boundary

A session is a bounded human/agent interaction, not an identity on which the project depends. Start with a new session/run identifier when tracking is useful, plus project identity and actor/tool context as available. A tool/model name is provenance, not decision authority; use the minimum useful identity. Do not require a permanent session log or access to previous chats. R05 is the authoritative recovery pointer; R07 captures meaningful change provenance through Git and linked records.

## Entry

- Identify the authorized repository, continuation line and applicable installed version (R08).
- Inspect remote head and any local working tree/pending branch; load context under WP06.
- Confirm scope, next safe activity, blockers, prior accepted decisions and explicit new owner direction. Record material new direction under WP02/WP03.
- Select a bounded increment: a result small enough that losing the uncommitted portion is tolerable and large enough to avoid administrative noise. Establish acceptance and next action.

## Checkpoint triggers

Checkpoint as soon as practicable after a material instruction or approval, significant evidence or work increment, material change in plan, blocked state, transfer, and before pausing/ending. For long tasks, checkpoint intermediate useful results before starting another large unit. A known impending limit is an additional trigger, not the primary mechanism. Do not rely on detecting chat expiry. Avoid per-token, per-message or purely cosmetic commits.

## Change transaction

Each meaningful operation uses a stable operation ID (for example UUID or project-scoped ID) when ambiguity/retry is possible. Reuse it for the same logical change; do not issue a new one merely because acknowledgement was lost. A commit message trailer such as ACCP-Operation: <id> plus relevant activity/decision IDs can carry this ID. For connectors without commit metadata support, link the ID in the pending journal or affected record. Existing Git commit IDs identify the revisions of completed operations; an operation ID is useful before an exact commit exists.

1. Read the current authorized base revision; identify intended affected paths/records. Check other changes and authority.
2. Materialize the outcome, decision/source/acceptance links, incomplete state and pointer in their canonical locations. Reconcile all affected records or label the unintegrated remainder.
3. Check links, scope, no sensitive content, and actual diff; preserve unrelated work. Use one commit for related records when supported. Do not claim an uncommitted draft is persisted.
4. Publish via authorized non-destructive Git workflow (direct fast-forward if permitted, or approved branch/merge workflow). Bind the commit to the checked base and operation ID.
5. Verify the published commit is reachable on the designated continuation ref, not merely created as an unreachable object or local commit. Read back relevant committed content or verify the exact tree and integration state; inspect for intervening conflicting changes. Use the available equivalent connector/CLI operations.
6. Only after verification report that progress is durable on that ref. The commit's own contents must not assert a future remote verification. Verification is observed after publication; a pointer may state what is intended/current at that revision. Git ancestry/content readback and returned SHA provide external evidence. Avoid infinite "verification of the verification" commits.

## Publication state (orthogonal to activity state)

| State | Meaning | Action |
|---|---|---|
| Working | Material not yet safely recorded | Capture promptly |
| Local recorded | Files/commit available locally, remote not verified | Report as local only; preserve exact revision and recovery route |
| Pending/uncertain | Write attempted, remote outcome unknown | Inspect remote under WP07 before retry |
| Partial | Only part of intended coherent update published | Document incomplete integration, prevent false completion, reconcile |
| Verified | Exact intended change reachable on designated ref, relevant contents checked | Report SHA/ref and current next action |

When a tool supports only independent file commits, first establish an explicit pending update/recovery record before publishing dependent changes, then reconcile/close it after verification. If that cannot be done safely, preserve the coherent changeset locally or on an authorized isolated branch and do not mark the continuation line complete. Never use force updates to paper over ambiguity.

## Minimal recovery pointer (R05)

- Active work reference(s), or no active work
- Next safe action and relevant acceptance condition/result link
- Outstanding decisions, blockers, partial work or pending integration
- Direct links to governing decisions, context and output(s) as required
- Actor/ownership reference where relevant
- Base revision for a pending operation if applicable (not a self-referential checkpoint commit hash)

Do not embed all past sessions, every known fact or complete work plan. The pointer corresponds to a committed state and references the source of truth. At pause or handoff, verify it reflects the next unfinished action. If not possible, return an explicit recovery note and location of any recoverable partial work.

Acceptance: simulate session interruption after a definition, decision, increment and pending write; a fresh agent should be able to identify the last verified state, pending work and safe next action.

## Resource-aware session management
Reassess model/effort at substantial task transitions, recommend escalation if needed and de-escalation when complexity falls. Follow [resource optimization](Resource-Optimization.md). If a switch is needed and cannot be performed directly, give the owner a concise recommendation; checkpoint before a handover when practical. No repeated routine prompts or unverified claims of usage.
