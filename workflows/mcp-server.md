# MCP server development

**Inputs:** existing MCP examples, transport/protocol version, tool list, input/output contracts, side effects, ownership/authorization boundaries and test fixtures.

**References:** [agents and MCP](../links/agents.md), [backend](../links/backend.md), [testing](../links/testing.md), [security](../links/security.md), [MCP specification](https://modelcontextprotocol.io/specification/latest), [MCP Inspector](https://github.com/modelcontextprotocol/inspector).

## Procedure

1. Read the actual server and callers. Match the repository's file structure, naming, lifecycle, transport, dependency management and error mapping. Confirm protocol capabilities using initialization and discovery; do not invent tools that are missing.
2. Describe each tool's purpose, required fields, conditional validation, valid ranges and example inputs in its schema and description. Ensure the actual validators agree with the advertised contract. Return actionable, bounded errors without secrets, raw sensitive data or misleading success claims.
3. Keep tool handlers thin, application operations separate from storage/external adapters, and result contracts consistent with the server and client. Preserve transport-level errors vs tool-level failure semantics.
4. Read-only tools must not mutate. For writes, enforce existing access/ownership rules, required confirmation, idempotency and stale-version or snapshot handling on the server. Resolve names only within the authorized scope; ask for disambiguation when needed. Never trust a model-generated opaque ID as evidence of success.
5. Verify the real advertised schema and invocation with MCP Inspector or a protocol client, using isolated data and controlled external dependencies. Test malformed args, missing required conditional fields, nonexistent IDs, duplicates, concurrent writes, retries, timeout/cancellation and access boundaries.
6. Exercise a real client/agent flow, not only direct Python calls. Confirm the current tool results and identifiers are available for later turns without unnecessary duplication, and that absent/failed calls cannot lead to claimed actions.

## Acceptance and report

- Discovery and invocation verified against the actual protocol; record supported transports/tool count, changed schemas, breaking changes (if any), successful calls and typed failures.
- Provide sanitized multi-turn traces and test counts. Distinguish tool execution, client parsing and model behavior. Mark missing dependencies BLOCKED.
- No live data mutations or remote deployment outside explicitly approved scope.
