# WP09 — Installation and maintenance

## Release and portability

The central repository ships a versioned protocol package and optional Python 3 standard-library tooling. A project copies the exact protocol into its own repository under .accp/protocol, with manifest.json (release identity, source revision and per-file SHA-256 inventory) and project.json (identity, branch, entry, role mapping). JSON is the candidate interchange format to avoid mandatory YAML libraries; Markdown remains the human/agent format. Tools are aids, not a dependency for agent operation. No online service or central checkout is needed to read installed rules or validate their file integrity manually.

This is a review candidate. Version 0.1.0-rc.2 is not a production release or pilot adoption. Obtain a package from an authorized trusted source/commit; a SHA-256 inventory detects content drift relative to that inventory, not malicious replacement of both inventory and files. Verify provenance and access separately. The source revision should be a known commit; exported local/uncommitted copies are explicitly identified as such.

## Required mapping

project.json uses schema_version 1 and has project_id, continuation_branch, entry and roles. Roles R01–R08 each map to one or more existing repository-relative paths (strings or arrays). R07 may also use the literal git-history; R08 must map to .accp/manifest.json and .accp/project.json. Map relevant existing domain records instead of duplicating them. Confirm content and authority manually; a path-valid role is not proof of substantive quality. The entry file contains a delimited ACCP link block, preserving existing instructions. The exact content/format of domain records is project-defined.

## Adoption

1. Obtain authorization, inspect existing instructions/records and check out the intended project root/revision. Review dirty or untracked work; do not overwrite.
2. Map R01–R08 to current authoritative records. Review any missing roles or ambiguous authorities; establish missing minimal content before adoption. See the central example configuration.
3. Review installation plan in dry-run mode, then install with authorized entry update (existing entry is preserved byte-for-byte except for the added delimited block). For a genuinely empty initialized Git repository, the new-project mode creates minimal editable starting records, identifies the owner/objective and does not invent project knowledge or decisions.
4. Validate structure and integrity locally, manually inspect the semantic mapping and entry/authority. Review the Git diff; commit/publish the adoption as an isolated change using WP05 and verify the remote continuation branch. Installation alone never publishes, approves or declares conformance.
5. Test fresh-agent continuation (WP10) before declaring an existing project successfully adopted.

The CLI is optional. A manual authorized agent can copy the same trusted package files, calculate SHA-256 inventory and create the same manifest and mapping, append the same logical entry block while preserving prior instructions, then verify. If a connector cannot safely install or validate, prepare a coherent local changeset or request the required authorized access rather than making partial main-branch changes.

## Version changes and rollback

- Check release identity, compatibility and migration notes, inspect package integrity and confirm owner approval for the version transition. Projects do not update silently.
- Use a clean local Git working tree and an isolated adoption/upgrade commit. Dry-run upgrade; the candidate tool supports only compatible schema 1 replacements and preserves project.json and entry. For a schema change, design and validate an explicit migration and backup first; do not run incompatible upgrade.
- Revalidate mapping, entry, protocol hashes, semantic authority and actual resume workflow. Review diff before publishing; verify remote state after publishing.
- If interrupted during replacement and .accp.previous exists, stop: inspect both directories and status, retain backups, and restore the known prior installation or finish verified replacement with owner authorization. Do not delete an unknown backup or automatically overwrite project records.
- Rollback uses the isolated install/upgrade commit as the unit of change. On an authorized branch, inspect later changes and revert the commit without rewriting history, resolving conflicts with the owner. Preserve project records and history. For uncommitted changes, restore only known installation files from a trusted checked revision after inspecting the diff; never use destructive blanket resets. Revalidate the restored state.
- Package-level compatibility and rollback are distinct from project-state changes. A migration affecting canonical records requires a dedicated approved transformation and restoration plan.

## Optional CLI (run from the approved central checkout)

    python tools/accp.py install --target /path/to/project --config /path/to/mapping.json --append-entry --dry-run
    python tools/accp.py install --target /path/to/project --config /path/to/mapping.json --append-entry
    python tools/accp.py validate --target /path/to/project
    python tools/accp.py upgrade --target /path/to/project --dry-run
    python tools/accp.py upgrade --target /path/to/project

For a new, empty initialized repository:

    python tools/accp.py install --target /path/to/project --new --project-id example --owner Owner --objective "Project objective" --branch main

To check an authorized remote checkpoint using Git:

    python tools/accp.py verify-checkpoint --target /path/to/project --remote origin --commit FULL_SHA --path PROJECT-STATUS.md --path WORK.md

The last command fetches the configured branch from the explicit remote, checks commit reachability and the named path contents at current fetched head. It does not prove the commit was approved or semantically correct. The validator checks strict configuration syntax, root-relative paths, mapping existence, entry integrity and installed file hashes. It does not certify semantic correctness, permissions, evidence quality or fresh-agent comprehension. No command automatically commits, pushes, merges, or changes an unrelated project.

## Owner-facing adoption and upgrade safeguards
Agents assess, map, install and validate within authorized access, preserving existing structures, naming conventions, instructions and methodology wherever possible. Before an upgrade, assess what changed, compatibility, migration/rollback risk, affected records and actual project benefit; recommend retaining the pinned version if upgrade is unnecessary. Do not automatically upgrade every project. Only request owner involvement for material decisions or permission constraints.
