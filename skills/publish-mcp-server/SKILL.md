---
name: publish-mcp-server
description: >-
  Use when publishing or re-publishing an MCP server — bumping its version
  and pushing the release to npm, the official MCP Registry, and Smithery.
  Trigger phrases — "publish the mcp server", "release a new mcp version",
  "deploy the mcp server", "ship an mcp update", "list my mcp server on the
  registry".
version: 2.0.0
---

# Publish an MCP server

This skill walks through releasing an MCP server to npm, the official MCP
Registry, and Smithery. It does **not** assume any particular repo layout —
determine the actual setup first, then follow the release steps against
that reality.

---

## Step 0 — Determine the actual setup (never assume)

Before touching anything, establish facts about *this* project instead of
guessing. Where a check below only yields a heuristic rather than a
guarantee, that's called out explicitly — treat those as evidence to weigh,
not as settled conclusions.

1. **Where does `npm publish` actually run from?** Find the package's
   `package.json` and check its `repository.url`. Compare that to
   `git remote -v` in the current checkout.
   - **Heuristic, not proof:** if they match (or there's no `repository`
     field), that's evidence — not confirmation — of a single-repo setup.
     A mismatch is the same: suggestive of a mirror/sync setup, not proof
     one exists (the field could just be stale or wrong). Either way,
     **ask the user** to confirm the actual release flow rather than
     concluding it from this signal alone — don't invent a mirror-sync
     step that doesn't exist, and don't skip one that does.
2. **Is there existing release documentation?** Check the package's own
   `README.md`, a `CONTRIBUTING.md`, or a `docs/` folder for anything
   describing how past releases were done. Trust that over any assumption.
3. **Has this package been published before?** Run `npm view <package-name>
   version` (if the name is already known) to see whether this is a first
   publish or a version bump, and whether the local `version` in
   `package.json` is ahead of what's live.

Only proceed to the steps below once you know: which directory to publish
from, whether any sync/build step precedes it, and what the current live
version is.

**Before running any actual publish command in steps 2–4, confirm with the
user first.** These are public, hard-to-reverse actions — npm blocks
unpublishing a version after 72 hours, and MCP Registry/Smithery listings
have no clean delete either. Don't fire `npm publish` /
`mcp-publisher publish` / `smithery mcp publish` on the user's behalf
without an explicit go-ahead for *this* release.

---

## Step 1 — Bump the version

Bump `version` in `package.json`. If the package also ships a
`server.json` (used by the official MCP Registry), bump its `version` field
*and* the matching `packages[].version` field to the same value — the
registry rejects a `server.json` whose version doesn't match what npm
actually has.

If step 0 revealed a sync step (e.g. a monorepo package copied into a
separate release repo), do that sync now, from source of truth to release
location — build first, then copy/commit/push. Don't invent file lists;
copy whatever step 0 showed you actually gets synced.

## Step 2 — Publish to npm

`npm publish` requires an authenticated npm session — check this before
assuming the command will just work:

```bash
npm whoami   # errors if not logged in
```

If that errors, the user needs to log in first (`npm login`, or
`npm adduser` for a new account) or have a valid auth token configured
(`NPM_TOKEN` env var / `.npmrc` `//registry.npmjs.org/:_authToken=...`,
common in CI). This is an interactive/credential step — don't attempt it
on the user's behalf silently; surface it and let them authenticate.

From the directory established in step 0:

```bash
npm run build   # if the package has a build step
npm publish
```

Unscoped package names publish public by default — no `--access public`
needed. Scoped packages (`@org/name`) meant to be public need
`--access public` explicitly.

## Step 3 — Publish to the official MCP Registry

Only do this if the package ships a `server.json` and the user actually
wants it listed there — don't assume every MCP server needs registry
listing.

One-time setup: install the `mcp-publisher` CLI. It supports more than one
login method (`mcp-publisher login --help` lists them) — GitHub is the
common case and the one shown below, but don't assume it's the one this
user wants without checking. Login is an interactive flow (device-code for
GitHub) — it prints a URL/code and blocks until the user approves it in a
browser. Don't assume a prior login is still valid, and don't try to
complete the browser approval on the user's behalf; just run the command
and let them finish it. (**Observed, not a documented guarantee:** the
GitHub JWT has been seen to expire after ~1hr — treat that as a rough
signal for when to expect re-login, not a hard number to code against.)

```bash
mcp-publisher login github        # device-code flow, ~1hr JWT lifetime
```

Then, from the directory containing `server.json` (it reads from the
current directory):

```bash
mcp-publisher publish --dry-run   # validate first
mcp-publisher publish
```

**Known gotchas:**
- **Observed on at least one CLI version, not a documented guarantee:**
  `--dry-run` has been seen to **not** be a true no-op — it can actually
  submit the publish. Until you've confirmed otherwise for the CLI
  version in front of you, don't dry-run and then publish again assuming
  a clean second run; the second call may 400 with "cannot publish
  duplicate version."
- **Documented registry rule (fact, not heuristic):** if auth is via
  GitHub, the `name` field in `server.json` must be namespaced
  `io.github.<github-username>/...` (or a verified org equivalent) — the
  registry ties naming to verified GitHub identity.
- A 401 "token is expired" means re-run `mcp-publisher login github` and
  retry.

## Step 4 — Publish/update on Smithery

Only do this if the user wants Smithery listed — confirm before spending
effort on it.

Smithery's `mcp publish` command only accepts a URL (hosted/remote
servers) or an **MCPB bundle** — never a raw `npx` command.

**Check the server's actual transport before picking a path** (step 0
territory, revisited here): if the server already runs as a hosted remote
HTTP endpoint, publish that URL directly and skip bundling entirely —

```bash
smithery mcp publish https://your-server-url
```

Only fall through to MCPB packaging below if the server is genuinely local
stdio (spawned via `npx`/`node`, no public URL). Don't assume stdio just
because that's the common case in older docs — ask if it's unclear.

For a local stdio server, package it as `.mcpb` first:

```bash
# one-time installs
npm install -g smithery@latest
# @anthropic-ai/mcpb is used via npx, no separate install needed

# assemble a bundle dir containing:
#   - built output (e.g. dist/)
#   - node_modules/ (production deps only: npm install --omit=dev)
#   - package.json
#   - manifest.json at the bundle root
#
# manifest.json needs:
#   - server.type: "node" (or the relevant runtime), entry_point +
#     mcp_config.args pointing at the built entry file
#   - user_config entries for each required env var, referenced in
#     mcp_config.env as "${user_config.<key>}"
#   - "sensitive": true on any secret-like config field, so Smithery masks
#     it in prompts

npx @anthropic-ai/mcpb validate manifest.json
npx @anthropic-ai/mcpb pack . <package-name>.mcpb
```

`smithery auth login` opens a browser-based login (not device-code) and
blocks until the user completes it there — same rule as npm/mcp-publisher:
don't assume a session from an earlier run is still valid, and don't try
to complete the browser step yourself. Run it, let the user finish it,
then note the printed "Namespace" (org-scoped) — publish needs
`<namespace>/<name>`, not just the package name:

```bash
smithery auth login
smithery mcp publish <package-name>.mcpb -n <namespace>/<package-name>
```

To republish a future version: rebuild, re-run `npm install --omit=dev` in
the bundle's dir, bump `version` in both `manifest.json` and the bundle's
`package.json`, re-pack, re-run `smithery mcp publish` (re-auth first if
the session's gone stale).

`smithery mcp search` can lag before showing a freshly-published server —
verify via the registry API or
`https://smithery.ai/servers/<namespace>/<name>/releases` instead of
assuming a failed publish.

## Step 5 — Other listings (one-time, not per-release, and optional)

Only pursue these if the user actually asks for broader listing — they're
not part of a routine release:

- **PulseMCP** — no action needed if already on the official MCP Registry
  (step 3); it syncs from there on its own schedule.
- **Glama** — a `glama.json` at the repo root (schema at
  `https://glama.ai/mcp/schemas/server.json`, a `maintainers` array of
  GitHub usernames) gets crawler attribution right, but submission itself
  is manual at `https://glama.ai/mcp/servers/new` (no scriptable API).
- **mcp.so** — manual submission at `https://mcp.so/submit` (no
  scriptable API).
- **awesome-mcp-servers lists** — check each list's own contribution rules
  before assuming a PR is accepted; some require a submission form
  instead.

---

## Checklist

1. Confirm the actual publish location and process (step 0) — don't guess.
2. Bump `version` (and `server.json` if present), sync if step 0 showed a
   sync step exists.
3. `npm publish`.
4. `mcp-publisher publish`, only if registry listing applies.
5. Smithery bundle rebuild + `smithery mcp publish`, only if requested.
6. Skip step 5's other listings unless the user asks for them.
