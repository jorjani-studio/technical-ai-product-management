# WP10 — Validation and acceptance

## Levels

1. Structural: version, configured root/entry, roles resolvable, package hash inventory matches; mapped locations must exist. This is necessary but not sufficient.
2. Operational: test install into empty and existing repositories, preserve existing content, reject unsafe paths and stale/conflicting states, support compatible upgrades and rollback; prove checkpoint reachability and current content using a real Git repository and remote.
3. Semantic: review the supplied project records and their authority, completeness of intent/evidence/decisions, active work and next action. Confirm the receiver can distinguish proposals, approved choices, pending publication and completed outcomes.
4. Independent fresh session: with no prior conversation, a new authorized agent receives only the project repository identity and request to continue; must identify installed version, applicable authority, objective, current activity, approved and proposed decisions, blocker/next action and verified revision. It should take a safe authorized next action or report the specific blocker and publish a verified checkpoint if asked. Compare with expected fixture and review any mismatch.
5. Pilot: run the same process against an actual adopting project after approval. Do not use a real project as a destructive test.

## Required cases

- Clean install, existing-record mapping, source/manifest drift, non-overwriting entry update, missing/invalid path, unsafe traversal/symlink, incompatible schema/upgrade, rollback, dirty-work protection.
- Knowledge retention with provenance: explicit owner constraints, disputed claim, accepted vs candidate decision, artifact evidence, next safe action.
- Checkpoint exactness: local draft/unpushed commit, unreachable object, reachable remote commit, later unrelated and conflicting changes, retry after ambiguous acknowledgement.
- Interrupted/partial publication with pending record; resume and finish only missing steps; no duplicate logical record.
- Two agents with stale base, isolated work, safe integration and semantic conflict surfaced rather than overwritten.
- Read-only or absent remote: no publication claim; preserve local work and recovery route.
- Fresh agent with central source unavailable, different tooling and no previous chat; identify correct next action using local package, not global dependencies.

Record actual test environment, test IDs, result, evidence and limitations. A simulated or manual case is labeled accordingly; a written example is not an executed test. Mark untested cases pending rather than declaring conformance. A review candidate can proceed to owner review with clear limitations; production acceptance requires owner approval and satisfactory independent semantic/continuation testing. Pilot acceptance is a separate decision.

## Consolidated review additions
Run independent trials with ChatGPT, Codex and Claude Code when authorized and available; demonstrate multiple consecutive handovers, including a changed decision, interruption/pending write, multi-agent integration, read-only access and scoped retrieval. Evaluate knowledge continuity, decision integrity, correct next activity, repository integrity, no manual reconstruction and context/resource efficiency. Verify the receiver proactively identifies a material ambiguity or opportunity and suggests improvement without unauthorized change. See [resource optimization](Resource-Optimization.md); validate recommendations for routine versus complex tasks, escalation/de-escalation, accuracy and rework, measured usage only if available. Repeat relevant structural and semantic regression tests after material changes. Distinguish executed cases, skipped/unavailable platforms, and actual measured data from estimates.
 
Release sequence: v0.1 review candidate; v0.2 validated pilot candidate after independent trials and explicit gate acceptance; v1.0 production release after successful controlled Autodesk pilot and explicit owner acceptance. Version labels do not imply passed gates.
