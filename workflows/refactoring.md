# Refactoring without changing behavior

**Inputs:** target repository and baseline commit, motivation, reference code style, non-negotiable interfaces, runtime and tests.

**References:** [architecture](../links/architecture.md), [testing](../links/testing.md), [upstream engineering skills](../catalog/README.md).

## Procedure

1. Inspect Git status and representative existing modules, tests and entrypoints. Record baseline tests, API/tool/event contracts, configuration keys, dependencies, migrations, observable side effects and performance expectations. Do not touch user changes; use an isolated copy/branch when needed.
2. Describe the specific code smell and intended improvement. Decide whether this is structural refactoring, behavior fix or both; do not hide behavioral changes in a refactor. Use existing conventions rather than inventing directory layers, adapters or authorization.
3. Identify callers and dependency direction. For each change, keep a small cohesive interface, move one concern at a time, and avoid duplicated implementations. Preserve names on external interfaces even when internal names improve.
4. Add characterization tests for fragile behavior; then move logic in small steps and run relevant tests after each slice. Keep SQL, configs and wire schemas unchanged unless a deliberate compatible change was agreed. Preserve cancellation, timeouts, transaction boundaries and concurrency behavior.
5. Review the final diff for unrelated edits, unused modules, accidental public contract changes, duplicated state, changed defaults and added runtime dependencies. Compare baseline and new implementation using the same real integration fixtures.
6. Run full tests and representative E2E paths on the supported runtime; document untested physical hardware or blocked dependencies. Where latency matters, compare measured performance in the same environment.

## Acceptance and report

Report the old vs new structure, exact changed paths, unchanged contracts, behavior changes explicitly requested, test counts and known differences. Explain the rollback path. Do not replace legacy folders, push, or deploy unless that action was authorized.
