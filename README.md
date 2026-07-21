# mcp-publish-skill

A Claude Code skill for releasing an MCP server to npm, the official MCP
Registry, and Smithery. It doesn't assume any particular repo layout — it
checks the project's actual publish setup first, then follows the release
steps against that reality.

## Install

Add this repo as a Claude Code plugin marketplace, or copy
`skills/publish-mcp-server/` into your project's `.claude/skills/`.

```bash
claude plugin marketplace add <this-repo-url>
claude plugin install mcp-publish-skill
```

## What it does

Once installed, Claude will pull in the skill automatically when you ask
it to publish or release an MCP server — see
`skills/publish-mcp-server/SKILL.md` for the full step-by-step process:
first confirming how *this* project actually publishes (single repo vs.
some other flow — never assumed), then the version-bump ordering, the
npm/registry/Smithery publish commands, and known gotchas (dry-run not
being a true no-op, token expiry, namespace requirements, etc.).
