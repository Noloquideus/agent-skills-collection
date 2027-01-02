# Release checklist

**Inputs:** authorized release target (repo, branch/tag, platforms, environment), current version, artifacts, CI workflows, signing policy and rollback plan.

**References:** [DevOps](../links/devops.md), [testing](../links/testing.md), [security](../links/security.md), [developer tooling](../links/developer-tools.md).

## Procedure

1. Confirm this is a release request, not just a local build. Inspect Git status, remote, latest tags and release conventions. Do not include unrelated edits, credentials, signing files or local logs.
2. Review contract/schema/config changes, migration order, backwards compatibility and rollback. Verify release version across all packages/platforms, monotonically increasing mobile version codes and the established signing identity. No new key or signature change without authorization; preserve installed data.
3. Run project tests, linters and production build on supported runtimes, including platform-specific and migration/upgrade checks. Record exact commands, results and any blockers; do not call failed checks passed.
4. Verify generated artifacts with checksums, expected package IDs, versions, signatures and filenames. Update changelog with factual changes. If assets are produced by CI, wait for the real artifacts and verify them there.
5. Commit reviewed changes and use the repository's agreed branch/tag/MR process. Publishing, pushing release tags, triggering deployment or contacting downstream services requires the user's release authorization. Never force-push or overwrite a published tag.
6. Follow all relevant CI jobs to completion. Verify the release page, expected downloadable artifacts and checksums; distinguish build success from deployment/rollout success. If CI fails, identify exact stage and leave the previous release available.
7. Provide a clear outcome: version, commit/tag, release URL, CI results, artifact list, migration/deployment status, known limitations and rollback instructions.

## Acceptance

Only report a release as published once the release and requested artifacts are verified. If an inaccessible dependency, runner, signing key or approval prevents publication, report what is ready and the specific blocker.
