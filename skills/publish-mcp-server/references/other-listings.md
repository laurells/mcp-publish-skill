# Other MCP listings — one-time, not per-release

Referenced from Step 5 of `SKILL.md`. Only relevant if "other listings"
was confirmed in scope per the Step 0 gate — these aren't part of a
routine release.

- **PulseMCP** — no action needed if already on the official MCP Registry
  (Step 3); it syncs from there on its own schedule.
- **Glama** — a `glama.json` at the repo root (schema at
  `https://glama.ai/mcp/schemas/server.json`, a `maintainers` array of
  GitHub usernames) gets crawler attribution right, but submission itself
  is manual at `https://glama.ai/mcp/servers/new` (no scriptable API).
- **mcp.so** — manual submission at `https://mcp.so/submit` (no
  scriptable API).
- **awesome-mcp-servers lists** — check each list's own contribution rules
  before assuming a PR is accepted; some require a submission form
  instead.
