# Providers

Skills stay tool-agnostic by declaring the **provider categories** they need instead of hardcoding specific vendors or tools.

## Resolution Protocol

When a skill asks you to resolve one or more categories, follow this order:

1. **Infer the provider from context** using the category's Context Signal (or a provider named by the user).
2. **Prefer CLIs first:** check if a CLI for that provider is installed (`command -v <bin>`) and authenticated.
3. **Fall back to MCP:** only if no matching CLI is installed or authenticated, inspect all available MCP servers/tools for one that serves the provider or category. If a CLI is installed but unauthenticated and you fall back to MCP, mention it briefly.
4. **Handle ambiguity or missing providers:**
    - Multiple ready providers and no context signal → ask the user which to use.
    - No ready CLI or MCP → stop early if the category is **required** (and tell the user what to install/authenticate/connect) or skip if **optional** (and tell the user the task was skipped).

## Categories

| Category            | Context Signal                                    |
| ------------------- | ------------------------------------------------- |
| **Chat**            | Channel name, thread URL or workspace             |
| **Source control**  | `git remote get-url origin`, repo or PR URL       |
| **Project tracker** | Ticket key (e.g. `PROJ-123`, `#123`) or issue URL |
| **Knowledge base**  | Doc/page URL or space name                        |
| **Monitoring**      | Alert, trace, or dashboard URL                    |
| **Design**          | Design file or frame URL                          |
| **CI/CD**           | Pipeline/run URL or repo workflow files           |

## Non-obvious CLIs

CLIs that an agent wouldn't guess by general knowledge:

- `twg` — Atlassian (Jira, Confluence, Bitbucket).
