# WP01 — Information architecture (review candidate)

The human owner authorizes the project, access and consequential decisions. ACCP supplies portable continuity rules, not a new project management system. A conversation is an interface to work; a verified repository state is the durable record.

## Boundaries

Central ACCP owns release rules, templates, tests and versions. A project installs a pinned self-contained protocol and owns its own configuration, authoritative knowledge, work and outputs. Do not send live project records to central ACCP. Do not silently change installed rules or depend on an unpinned central document in order to resume.

The project MUST make the following logical roles discoverable from its entry and configuration. They need not be separate files. Existing equivalents are preferred. Empty but established roles are acceptable at initiation; missing or inaccessible roles are reported as limitations.

| Role | Authoritative content |
|---|---|
| R01 | Project identity, objective, scope/exclusions, owner and approval/authorization boundaries |
| R02 | Material intent, domain knowledge, requirements, assumptions, evidence and uncertainty |
| R03 | Decisions, disposition, authority, rationale and supersession |
| R04 | Work outcomes, status, constraints, accountability and acceptance |
| R05 | Compact recovery pointer (links to current work, next action, dependencies, pending decisions) |
| R06 | Actual outputs or durable references and relevant revisions |
| R07 | Change/checkpoint provenance, relevant actor/base/result and recovery state (Git history plus relevant records) |
| R08 | Installed release and integrity, project configuration, role mapping and continuation line |

Each mutable fact has one authoritative location at the appropriate scope. Use stable project-scoped identifiers or existing native IDs and resolvable repository-relative paths; cite an immutable revision when exact evidence matters. A projection or summary must point to its source and must not become a competing authority. Resolve contradictory sources or flag them for owner review.

A project may organize records as Markdown, structured records, or other accessible native artifacts. Agents must be able to obtain the context needed for their task with authorized tools; if a role lives behind inaccessible storage, report the missing access and do not claim complete recovery. No required separate SaaS or database.

See WP02–WP08 for operating rules and the local START file for entry. Installation/upgrade rules are in WP09.

## Proportionality and resources
Keep R01–R08 logical, not a mandatory file or form for every role. Routine administration belongs to agents. A material model/effort recommendation or change may be captured with R04/R07 using existing fields or notes, not a separate obligatory register; follow [resource optimization](Resource-Optimization.md).
