# LLM and prompt evaluation

**Inputs:** baseline and candidate, target real API/client contract, sanitized cases, expected policy and behavior, environment and evaluation budget.

**References:** [LLM catalog](../links/llm.md), [testing](../links/testing.md), [observability](../links/observability.md), [Promptfoo](https://www.promptfoo.dev/), [Ragas](https://docs.ragas.io/).

## Procedure

1. State the hypothesis and pass/fail rules before test execution. Version/hash prompts, model IDs, generation settings, tool schemas, RAG corpus/index, fixtures and application commit. Change exactly the component under evaluation; all other relevant settings stay identical.
2. Build a scenario matrix with every supported route, tool or campaign type, expected actions, user refusals, ambiguous responses, unrelated questions, follow-up/correction, out-of-order replies, malformed/empty model output and failures of external dependencies. Combine multi-turn paths (four or more messages where meaningful) with focused edge cases. Maintain a diverse smoke subset.
3. Run both variants through the actual service boundary and serializer. Do not fabricate a payload that bypasses routing, or substitute a different response schema. Use new chat IDs and isolated fixtures for each run, controlled mock side effects and identical starting state; redact secrets and personal data.
4. Save sanitized outbound input shape, parsed output, tool calls/results, state transitions, user-facing text, retrieval evidence, latency and token metrics. Measure separately: schema correctness, business outcome, grounded facts, unsupported promises, side effects, refusal handling and performance. A valid response can still be behaviorally wrong.
5. Use deterministic assertions for contracts/actions and defined rubrics for language quality. If a judge model is used, use one rubric and fixed judge settings for all variants; manually review material disagreements. Repeat nondeterministic cases when needed. Never score missing context or disabled RAG as if the full system ran.
6. Classify each case PASS, FAIL or BLOCKED with reason. Distinguish app defects, model defects, test-harness defects and missing fixtures. Keep null metrics unknown rather than zero. Report denominators, per-scenario comparison, regressions, tail latency and token/cost figures when measured.
7. Fix actual failures, rerun targeted cases and smoke/regression suites, and complete full-context test-stand checks before recommending production adoption.

## Acceptance and report

Provide a reproducible manifest, the case matrix and raw sanitized artifacts, summary by variant and scenario, exact commands, counts and blocked reasons, and a short list of prioritized defects. Recommend release only if required gates are satisfied; do not silently replace a prompt in production.
