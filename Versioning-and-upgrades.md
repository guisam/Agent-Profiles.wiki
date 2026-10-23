# Versioning and upgrades

Use the application version to identify a completed task's changes. The version is stored in `package.json`; keep the root package versions in `package-lock.json` synchronized.

## Choose the task's version bump

Apply the highest applicable bump once per completed repository task:

| Change | Bump | Example |
| --- | --- | --- |
| Minor revision, bug fix, or documentation change | Patch | `1.2.3` → `1.2.4` |
| New feature | Minor; reset patch | `1.2.3` → `1.3.0` |
| Backward-incompatible rewrite of the configuration YAML | Major; reset minor and patch | `1.2.3` → `2.0.0` |

Check version-dependent fixtures, packaging checks, and documentation when updating the version. Changing version metadata does not publish a package, create a release, or authorize a Git tag.

## Complete the task

After implementation, appropriate verification, and the version update, update the wiki as the final completion step. Describe the relevant behavior changes and any necessary upgrade instructions. If publication is blocked, report that limitation explicitly.

For an incompatible configuration change, include the affected old and new formats, before/after examples, migration steps, required user actions, and verification of the upgraded configuration. Keep the application version distinct from the YAML format's schema version.

## Source update: 0.1.0 to 0.2.0

The working 0.2.0 source adds the [assistant-assisted guided evaluation workflow](https://github.com/guisam/Agent-Profiles/wiki/Guided-skill-evaluation). This is a feature version bump; the package remains unpublished. The guide uses the existing CLI and bridge and does not add a runner or alter configuration YAML, managed locks, packages, stamps, plans, results, or promotion formats. No schema migration is required for this update.

Keep project configuration, pins and retained evidence. When using a packed source build, rebuild and deliberately install the new `agent-profiles-0.2.0.tgz` artifact after its package checks; changing a source checkout does not upgrade an installed copy. Start the guided flow with read-only inspection. Paid runs and adoption still require their own explicit decisions, and two-model live review-quality qualification is pending.

## Beta releases

The maintainer has not yet selected the beta numbering convention. No beta version is assigned by this policy. The current working application manifest is `0.2.0`, unpublished; this policy documentation does not announce a release or a configuration migration.

[Return to the documentation home](https://github.com/guisam/Agent-Profiles/wiki).
