---
name: publish-mcp-server
description: >-
  Use when publishing or re-publishing a version of an MCP server that lives
  inside a private monorepo but ships from a separate public mirror repo —
  bumping its version, syncing the monorepo source into the public mirror,
  and pushing the release to npm, the official MCP Registry, and Smithery.
  Trigger phrases — "publish the mcp server", "release a new mcp version",
  "deploy the mcp server", "ship an mcp update", "sync the mcp mirror repo",
  "bump the mcp server version".
version: 1.0.0
---

# Publish an MCP server (monorepo source → public mirror → registries)

This skill encodes an already-battle-tested release process, not a generic
tutorial. Follow it exactly — the ordering and gotchas below come from a
real release where skipping a step (or doing it out of order) broke the
registry listing or produced a rejected publish.

**Shape of the setup this assumes:**
- The MCP server's actual source lives in a private monorepo
  (`packages/<mcp-package>/` or similar).
- A separate **public** GitHub repo mirrors just that package — this is
  what `npm publish`, `mcp-publisher`, and Smithery all point at, so the
  private monorepo source never has to go public.
- `package.json` and `server.json` both carry a `version` field that must
  stay in lockstep with each other and with the published npm version.

If the project you're in doesn't have a mirror repo yet (first-ever
publish), skip step 2 below and instead extract the package into a new
public repo once, then proceed from step 3.

---

## Step 1 — Bump the version

In the monorepo, bump `version` in **both**:
- `packages/<mcp-package>/package.json`
- `packages/<mcp-package>/server.json` (the `version` field *and* the
  matching `packages[].version` field)

These two must match exactly, and must match the version you're about to
publish to npm — the MCP Registry rejects a `server.json` whose version
doesn't match what npm actually has.

## Step 2 — Sync monorepo source into the public mirror

Build first, then copy the built output and manifest files across:

```bash
cd packages/<mcp-package>
npm run build

# copy into the public mirror checkout (adjust path to your mirror clone):
cp package.json package-lock.json server.json <mirror-repo>/
cp -r dist <mirror-repo>/
```

Rebuild inside the mirror repo too (don't just copy `dist/` blindly if the
mirror has its own install step) — commit and push:

```bash
cd <mirror-repo>
npm install
npm run build
git add -A
git commit -m "release: v<version>"
git push
```

## Step 3 — Publish to npm

From **inside the public mirror repo** (this is the directory npm publishes
from, not the monorepo):

```bash
npm run build
npm publish
```

Unscoped package names publish public by default — no `--access public`
needed. If the package is scoped (`@org/name`) and meant to be public, add
`--access public` explicitly.

## Step 4 — Publish to the official MCP Registry

One-time setup: install the `mcp-publisher` CLI. Then, from inside the
public mirror repo (it reads `server.json` from the current directory):

```bash
mcp-publisher login github        # device-code flow, ~1hr JWT lifetime
mcp-publisher publish --dry-run   # validate first
mcp-publisher publish
```

**Gotchas, from an actual release:**
- `--dry-run` is **not** a true no-op on some CLI versions — it can
  actually submit the publish. Don't dry-run and then publish again
  expecting a clean second run; the second call may 400 with "cannot
  publish duplicate version."
- If auth is via GitHub, the `name` field in `server.json` must be
  namespaced `io.github.<your-github-username>/...` (or an org
  equivalent) — the registry ties naming to verified GitHub identity.
- If a publish attempt returns 401 "token is expired," just re-run
  `mcp-publisher login github` and retry.

## Step 5 — Publish/update on Smithery

Smithery's `mcp publish` command only accepts a URL (hosted/remote
servers) or an **MCPB bundle** — never a raw `npx` command. For a local
stdio server, package it as `.mcpb` first:

```bash
# one-time installs
npm install -g smithery@latest
# @anthropic-ai/mcpb is used via npx, no separate install needed

# assemble a bundle dir containing:
#   - dist/ (built output)
#   - node_modules/ (production deps only: npm install --omit=dev)
#   - package.json
#   - manifest.json at the bundle root
#
# manifest.json needs:
#   - server.type: "node", entry_point + mcp_config.args pointing at dist/index.js
#   - user_config entries for each required env var, referenced in
#     mcp_config.env as "${user_config.<key>}"
#   - "sensitive": true on any secret-like config field, so Smithery masks
#     it in prompts

npx @anthropic-ai/mcpb validate manifest.json
npx @anthropic-ai/mcpb pack . <package-name>.mcpb

smithery auth login   # opens a browser URL, not device-code
# note the printed "Namespace" (org-scoped) — publish needs <namespace>/<name>

smithery mcp publish <package-name>.mcpb -n <namespace>/<package-name>
```

To republish a future version: rebuild `dist/`, re-run
`npm install --omit=dev` in the bundle's server dir, bump `version` in
both `manifest.json` and the bundle's `package.json`, re-pack, re-run
`smithery mcp publish` (re-auth first if the session's gone stale).

Note: `smithery mcp search` can lag before showing a freshly-published
server — verify via the registry API or
`https://smithery.ai/servers/<namespace>/<name>/releases` instead of
assuming a failed publish.

## Step 6 — Other listings (mostly one-time, not per-release)

These don't need to be redone on every release, only checked once:

- **PulseMCP** — no action needed; it syncs from the official MCP
  Registry (step 4) on its own schedule.
- **Glama** — add a `glama.json` at the mirror repo root (schema at
  `https://glama.ai/mcp/schemas/server.json`, just a `maintainers` array
  of GitHub usernames) so crawler attribution is correct, then manually
  submit once at `https://glama.ai/mcp/servers/new` (Cloudflare-fronted,
  no scriptable API).
- **mcp.so** — manual one-time submission at `https://mcp.so/submit`
  (also no scriptable API).
- **awesome-mcp-servers lists** — check each list's own contribution
  rules before assuming a PR is accepted; some require a submission form
  instead.

---

## Quick checklist for "just ship the next version"

1. Bump `version` in `package.json` + `server.json` (monorepo).
2. Build, copy `dist/` + manifest files into the mirror repo, commit, push.
3. `npm publish` from inside the mirror repo.
4. `mcp-publisher publish` from inside the mirror repo.
5. If the Smithery bundle needs updating: rebuild, re-pack `.mcpb`,
   `smithery mcp publish`.
6. Skip step 6 above unless something about maintainers/listing changed.
