# Toolbox

Personal store for links, custom skills, agents, workflows, and a catalog of upstream agent skills.

## Contents

### Resources

- [links/ui.md](links/ui.md) - UI libraries, GitHub repos, and design references
- [links/mobile-desktop.md](links/mobile-desktop.md) - native mobile and desktop frameworks, UI and quality
- [links/agents.md](links/agents.md) - agent skills, agents, plugins, and MCP servers
- [links/llm.md](links/llm.md) - LLM models, API providers, serving, and evaluation tools
- [links/prompts.md](links/prompts.md) - saved prompt instructions and activation pages
- [links/languages.md](links/languages.md) - programming languages and official project sites
- [links/backend.md](links/backend.md) - frameworks, API contracts, ORM and background jobs
- [links/databases.md](links/databases.md) - databases, storage engines, and comparison catalogs
- [links/messaging.md](links/messaging.md) - message brokers and event streaming platforms
- [links/architecture.md](links/architecture.md) - architecture patterns, system design, and modeling
- [links/testing.md](links/testing.md) - unit, integration, contract, UI, and performance tests
- [links/devops.md](links/devops.md) - containers, Kubernetes, CI/CD and infrastructure
- [links/observability.md](links/observability.md) - metrics, traces, logs and profiling
- [links/security.md](links/security.md) - defensive engineering, supply chain and AI security
- [links/developer-tools.md](links/developer-tools.md) - HTTP/DB clients, terminal tools and quality checks

### Agent resources

- [AGENTS.md](AGENTS.md) - navigation and maintenance instructions for coding agents
- [workflows/](workflows/README.md) - practical playbooks for microservices, MCP, LLM evaluation, refactoring, native UI and releases
- [skills/](skills/) - custom skills
- [agents/](agents/) - custom agents
- [catalog/README.md](catalog/README.md) - curated upstream agent skills

## Custom skills

| Skill | Purpose |
| --- | --- |
| [ui-component-sources](skills/ui-component-sources/SKILL.md) | Ready-made UI libraries, catalogs, and GitHub UI repos |
| [git-workflow](skills/git-workflow/SKILL.md) | Corporate Git workflow for Jira tasks and GitLab merge requests |

## Usage

Copy a skill folder into the agent skills directory you use, or point the agent at this repository. Add new links under `links/`, new skills under `skills/`, new agents under `agents/`, and reusable playbooks under `workflows/`. Use the [agent guide](AGENTS.md) to choose the right resource rather than loading everything.

## Maintenance

[Link checks](.github/workflows/link-check.yml) run on Markdown changes and weekly. Local paths and anchors are checked offline and must pass; external HTTP(S) results are advisory because public sites may block automated requests or rate-limit them. Review the Actions job summary before changing a flagged link. See [local verification commands](AGENTS.md#link-checks).
