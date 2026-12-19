# WP07 — Interruption and recovery

## Recovery invariant

Never confuse a remembered outcome, local file, returned object SHA, attempted write or successful API call with verified continuation-state durability. Loss of uncaptured chat content cannot be magically repaired. Preserve verified progress and make the missing portion explicit. Do not manufacture earlier intent, approvals or work.

## Triage

1. Identify repository, authorized continuation branch/ref, latest accessible remote commit, installed version and current R05. Check working tree, unpushed commits, pending records and authorized work branches when available.
2. Determine expected operation ID/base/change intent (if recorded). Inspect actual remote state and relevant contents before retrying.
3. Classify and choose the smallest safe recovery action.

| Scenario | Recovery action |
|---|---|
| Chat ended cleanly after verified checkpoint | Read latest R05 and canonical records; continue from verified state. |
| Draft only existed in lost chat | Resume last durable state; identify missing work without pretending it can be recovered; ask only for unavailable consequential input. |
| Local changes/unpushed commit accessible | Inspect diff and operation ID; preserve local work, reconcile with latest authorized head, publish only with permission, verify. |
| Remote commit created but ref not advanced | It is not yet durable on the specified continuation line; inspect ancestry/content and current head, integrate safely or record pending. |
| Write acknowledgement lost | Check operation ID, known SHA, target ref ancestry and affected records; if already integrated do not duplicate. If uncertain, do not blindly retry. |
| Head advanced or stale file | Inspect diff and intended change; merge/rebase or recreate on current base only after resolving conflicts and preserving unrelated work. |
| Partial multi-file publication | Use pending record, operation ID and affected paths to identify completed/missing steps; keep incomplete state visible, reconcile or reverse authorized failed increment. |
| Remote inaccessible/read-only | Preserve local evidence if available; clearly identify last verified baseline (or unknown), pending work and exact recovery route. Do not claim remote persistence. |
| Sensitive or corrupted record | Stop propagation, protect access, preserve authorized forensic evidence; owner coordinates remediation. Do not delete/force rewrite without authorization. |
| Unresolved governing decision or contradictory current facts | Surface conflict, evidence and safe interim boundary; do not continue consequential affected work until resolved. |
| Wrong repo/branch/version | Stop writes, verify identity, and ask only as needed; do not move content without authorization. |

## Verification checklist

For a Git CLI workflow, identify actual remote URL/ref without exposing credentials; fetch authorized ref, inspect ancestry (git merge-base --is-ancestor <expected-commit> <fetched-ref>) and relevant contents at that ref (or exact revision). For connectors use equivalent branch/commit/compare and file readback. A commit may be reachable but later superseded: verify the relevant current content still reflects the intended outcome or document its authorized successor. Ref updates must be non-destructive and use expected base/fast-forward or normal approved merge workflow. Never force-push to solve an interrupted operation.

If writes cannot be verified atomically, record pending operation details as supported: operation ID, project/branch, base, intended outcome and affected paths, known partial writes/SHAs, actor, next safe action. Do not create redundant pending records for verified completed operations. Reconcile and clear the pending pointer with evidence after integration. Where no durable pending record can be created, promptly communicate the exact limitation and local artifact location if available; uncaptured future loss remains possible.

## Completion reporting

Report which ref/revision was verified, what actually exists, what is outstanding, and next action. A verified checkpoint is evidence of publication, not necessarily domain correctness/owner approval. If no remote access, report local or unknown only. Recoveries that change approved direction require WP03 authority.

Acceptance: repeated recovery attempts do not duplicate logical changes, diverging work is not overwritten, incomplete publication is visible, and the owner is not asked to reconstruct information already present.
