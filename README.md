# mcp-publish-skill

[![skills.sh](https://skills.sh/b/laurells/mcp-publish-skill)](https://skills.sh/laurells/mcp-publish-skill)

A Claude Code skill for releasing an MCP server to npm, the official MCP
Registry, and Smithery. It doesn't assume any particular repo layout — it
checks the project's actual publish setup first, then follows the release
steps against that reality.

## Install

Via the [skills.sh](https://skills.sh) CLI (works across Claude Code and
70+ other agents):

```bash
npx skills add laurells/mcp-publish-skill --skill publish-mcp-server
```

Or add this repo as a Claude Code plugin marketplace, or copy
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
some other flow — never assumed), then the version-bump ordering and the
npm/registry/Smithery publish commands, with one consolidated
confirmation gate up front rather than scattered asks.

`SKILL.md` itself stays lean — full setup detail and per-destination error
tables (dry-run quirks, token expiry, namespace requirements, 2FA, billing
errors, etc.) live in `skills/publish-mcp-server/references/` and are
pulled in only when a check actually needs them.
