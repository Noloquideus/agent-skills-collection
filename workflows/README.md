# Engineering workflows

Original agent-facing playbooks with explicit steps, checks and deliverables. They are reusable instructions, not scripts or an automatically installed agent skill.

| Workflow | Use when |
| --- | --- |
| [Microservice](microservice.md) | Create or extend a backend service |
| [MCP server](mcp-server.md) | Implement a tool or MCP integration |
| [LLM evaluation](llm-evaluation.md) | Compare prompts, models, routing or RAG |
| [Refactoring](refactoring.md) | Reorganize existing code while preserving contracts |
| [Native UI](native-ui.md) | Improve Android, desktop or other native UI |
| [Release](release.md) | Validate and publish an authorized release |

## How to use

Give the agent the target repository, acceptance criteria and a link to the relevant workflow. For example: "Apply the microservice workflow to this service. Preserve existing HTTP contracts, use the repository's conventions, and run tests locally. No production changes."

The workflow never overrides the user's authorization or the target project's instructions. Stop at an explicit blocker rather than inventing evidence or silently changing the requested scope.
