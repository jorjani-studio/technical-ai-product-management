# WP08 — Multi-agent coordination

## Default mode

One authorized integration writer per project continuation line, even when many agents read or propose changes. For a solo owner and agent this is the ordinary workflow; do not impose persistent leases, agent registries or branch overhead on routine single-writer work. Verify the base before changes regardless of mode.

## Concurrent mode

When explicitly authorized, coordinate by work identity, ownership and isolated branch or equivalent changeset. The owner designates the integrator (may be an agent within delegated scope). A repository record cannot grant privileges beyond actual authorization. Different agents may support different tools; require equivalent outcomes rather than a particular vendor.

| Role | Responsibility |
|---|---|
| Owner | Scope, authority, consequential conflict/approval resolution |
| Integrator | Validate/reconcile changes, maintain authoritative continuation line, publish and verify coherent checkpoints |
| Contributor | Work within assigned scope and base, isolate changes, provide outcome/evidence and pending issues; do not overwrite another agent's work |
| Reviewer | Review relevant evidence and criteria; record findings; accept only when authorized |

Agents may hold multiple roles in a solo workflow. Capture assignment in existing activity records: activity ID, assigned actor/run, scope of writes, checked base, branch/changeset, intended output and dependencies, current status, integration instructions. Do not duplicate all work in a new assignment board.

## Concurrency controls

1. Review base revision and governing decisions before starting. Assign non-overlapping outcomes when possible. Multiple contributors must not edit the same canonical record concurrently without integration coordination.
2. Isolate work on a named authorized branch or local changeset. Preserve provenance via activity/operation IDs and commit links. Keep interim output marked as branch-local/pending, not authoritative on main.
3. Before transfer, commit or otherwise durably preserve the authorized contribution, give integrator exact base/ref/revision, intended outcome, affected records, validation, unresolved issues and next action.
4. Integrator checks current continuation head and compares changes; resolves textual and semantic conflicts (including different facts, approvals and statuses), validates dependencies and updates pointers. Escalate consequential unresolved conflicts to owner; use non-destructive integration.
5. Publish and verify under WP05/WP07. Record acceptance/integration against contributor activity. Do not mark work authoritative just because branch commit exists.
6. If assignment is abandoned or an agent disappears, inspect durable contribution before reassigning. Mark ownership transfer and base; re-use existing work, preserve unintegrated artifacts when authorized. Never treat a stale writer's claim as a live lock or silently delete their output.

A branch protection or expected-head fast-forward check is stronger than informal "ownership" alone. Simultaneous writers may still race; reject stale-base changes, reload and reconcile. Do not use force pushes or assume connector access implies atomic multi-file updates. Where safe integration cannot be guaranteed, use serial writes and report limitations.

Acceptance: two contributors can work on distinct outcomes, the integrator can reconcile an overlap without losing either change, and a fresh agent can recover assignment status and next action after interruption.

## Capability-aware allocation
Allocate work by necessary capability, reasoning, tool access, risk and integration overhead, not strongest available model by default. Follow [resource optimization](Resource-Optimization.md); maintain authorization and single-writer/isolated integration rules. Avoid unnecessary agent handoffs, duplicated research or context loading.
