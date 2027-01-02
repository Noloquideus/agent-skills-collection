# Microservice development

**Inputs:** target repo, use case, existing architectural references, HTTP/event contracts, data ownership, runtime constraints and deployment policy. If extending a service, treat existing behavior as the baseline.

**References:** [backend](../links/backend.md), [architecture](../links/architecture.md), [testing](../links/testing.md), [observability](../links/observability.md), [DevOps](../links/devops.md).

## Procedure

1. Inspect the repository, adjacent services, build/runtime version, entrypoints, settings, dependency injection, schema/migrations and tests. Identify uncommitted changes and avoid overwriting them.
2. Draw the request path: entrypoint -> validation -> application/domain operation -> repository or external adapter -> response. List failure paths and business invariants. Choose only the layers used by the local project; do not introduce a framework just for consistency with a generic template.
3. Define or preserve versioned request/response/event schemas, status codes, streaming behavior and compatibility. Document what changes and what remains stable. Reuse existing trust and configuration patterns; do not silently add secrets, tokens, infrastructure or migrations.
4. Implement one vertical slice and tests, then extend. Keep business logic isolated from transport and persistence. Bound timeouts, explain retry eligibility, make side effects idempotent where required and handle cancellation/concurrent updates correctly. Do not retry an uncertain non-idempotent operation blindly.
5. Where storage changes are required, design additive migrations, rollback and old/new version compatibility. Run migration tests against disposable storage. Keep deployment migrations under the project's established policy.
6. Instrument latency, errors, request/trace IDs and resource usage without logging sensitive payloads. Validate failure, empty, malformed and timeout cases; use existing monitoring conventions.
7. Test with unit, real integration, contract and end-to-end checks; use [Testcontainers](https://testcontainers.com/) where convenient. Benchmark only when performance requirements warrant it.

## Acceptance and report

- Contract diff reviewed, new and existing tests pass on the target runtime, real adapters tested or explicitly blocked.
- Paths changed, architecture sketch, exact commands and pass/fail/blocked counts, configuration or migration requirements, known limitations and rollback steps.
- Local changes only unless publication or deployment was explicitly authorized.
