# mcp-publish-skill

A Claude Code skill that encodes the exact, tested steps to release an MCP
server whose source lives in a private monorepo but ships from a separate
public mirror repo to npm, the official MCP Registry, and Smithery.

## Install

Add this repo as a Claude Code plugin marketplace, or copy
`skills/publish-mcp-server/` into your project's `.claude/skills/`.

```bash
claude plugin marketplace add <this-repo-url>
claude plugin install mcp-publish-skill
```

## What it does

Once installed, Claude will pull in the skill automatically when you ask
it to publish, release, or sync an MCP server — see
`skills/publish-mcp-server/SKILL.md` for the full step-by-step process,
including the version-bump ordering, the npm/registry/Smithery publish
commands, and gotchas learned from a real release (dry-run not being a
true no-op, token expiry, namespace requirements, etc.).
