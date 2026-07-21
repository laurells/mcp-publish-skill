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
   - **Heuristic, not proof:** a match (or no `repository` field) is
     evidence — not confirmation — of a single-repo setup; a mismatch is
     evidence, not proof, of a mirror/sync setup (the field could just be
     stale or wrong). If the result is a mismatch, or anything else about
     the setup is unclear, **stop here and ask the user to confirm the
     actual release flow before proceeding to Step 1** — don't invent a
     mirror-sync step that doesn't exist, and don't skip one that does.
     Only proceed without asking when the match is clean *and* step 0.2/0.3
     below don't surface anything contradicting it.
2. **Is there existing release documentation?** Check the package's own
   `README.md`, a `CONTRIBUTING.md`, or a `docs/` folder for anything
   describing how past releases were done. Trust that over any assumption.
3. **Has this package been published before?** Run `npm view <package-name>
   version` (if the name is already known) to see whether this is a first
   publish or a version bump, and whether the local `version` in
   `package.json` is ahead of what's live.
4. **What transport does the server use?** Local stdio (spawned via
   `npx`/`node`, no public URL) or a hosted remote HTTP endpoint? Check
   the server's own README/config for how clients actually connect to it.
   This decides which Smithery path applies in Step 4. If it's not
   obvious, this is one of the things to ask about in the single gate
   below — don't guess it from what's common in older docs.

Only proceed to the steps below once you know: which directory to publish
from, whether any sync/build step precedes it, what the current live
version is, and the server's transport.

**Stop here — one consolidated round of questions, then one explicit
go-ahead, before touching Steps 2–5. Ask all of this together, don't
re-ask it piecemeal as you reach each step:**

1. **Scope** — which destinations does this release cover? npm (Step 2)
   is assumed; confirm whether the MCP Registry (Step 3), Smithery
   (Step 4), and/or the one-time "other listings" (Step 5) are in scope
   for this release. Treat silence on Registry/Smithery/Step 5 as **no**,
   not as implied yes.
2. **MCP Registry login method** (only if Registry is in scope) — GitHub
   is the default `mcp-publisher` login this skill assumes; confirm that's
   right if it's not already obvious.
3. **Server transport** (only if Smithery is in scope and step 0.4 above
   didn't already settle it) — remote HTTP URL, or local stdio needing
   MCPB bundling?
4. **Go-ahead** — explicit "yes, publish this version" for *this specific
   release*. These are public, hard-to-reverse actions (npm blocks
   unpublishing a version after 72 hours; MCP Registry/Smithery listings
   have no clean delete), so a general "publish this" request earlier in
   the conversation doesn't count as this go-ahead — get it here, for this
   release, then proceed without asking again per-destination.

What this gate does **not** cover: the *mechanical* waits inside Steps
2–4 (completing a browser/device-code login, entering a 2FA code). Those
are physical actions the user performs in the moment the CLI actually
prompts for them, not decisions — each step still pauses in place for
those regardless of what's answered here.

---

## Step 1 — Bump the version

**Pick patch/minor/major by semver rules applied to the actual change, not
by default.** Don't reach for a patch bump out of habit — figure out which
level is correct, then confirm it if there's any ambiguity:

- **Patch** (`x.y.Z`) — bug fixes, docs, internal refactors; no change to
  the tool/API surface a client would notice.
- **Minor** (`x.Y.z`) — new tools, new optional parameters, new
  capabilities — backwards-compatible additions.
- **Major** (`X.y.z`) — anything that breaks an existing client: a
  removed/renamed tool, a required-parameter change, a changed response
  shape, a changed transport/auth requirement.

If the user has said what kind of change this is ("just a bugfix",
"I added a new tool"), map that to the semver level above rather than
re-deriving it. If they haven't, and it's not obvious from the actual
diff, **stop and ask which level applies** — don't guess silently, since
picking the wrong level here is exactly the kind of inconsistency this
skill exists to prevent.

Once the level is decided: bump `version` in `package.json` accordingly.
If the package also ships a `server.json` (used by the official MCP
Registry), bump its `version` field *and* the matching
`packages[].version` field to the same value — the registry rejects a
`server.json` whose version doesn't match what npm actually has.

If step 0 revealed a sync step (e.g. a monorepo package copied into a
separate release repo), do that sync now, from source of truth to release
location — build first, then copy/commit/push. Don't invent file lists;
copy whatever step 0 showed you actually gets synced.

## Step 2 — Publish to npm

**Pre-flight checks — run these before the auth check below, and before
`npm publish` itself:**

```bash
git status          # working tree should be clean
npm run build        # if the package defines a build script — must succeed
npm test             # if the package defines a test script — must pass
npm run lint         # if the package defines a lint script — must pass
npm pack --dry-run   # preview exactly what would be published, without publishing
```

- **`git status`** — uncommitted changes mean the tarball you're about to
  publish won't match what's in version control. If it's dirty, **stop and
  ask** whether to commit first; don't publish out of sync with git.
- **`npm test` / `npm run lint`** — only run these if `package.json`'s
  `scripts` actually defines them; don't invent a command that doesn't
  exist. If either fails, **stop — don't publish on red.**
- **`npm pack --dry-run`** — lists every file that would actually ship.
  Read the output, not just the exit code: check for a missing `dist/`
  (forgot to build), an accidentally-included `.env`/`node_modules`/`.git`,
  or anything the package's `files` field should have excluded.

Only move on to the auth check and `npm publish` once all of the above
pass. `npm publish` requires an authenticated npm session — check this
before assuming the command will just work:

```bash
npm whoami   # errors if not logged in
```

If that errors, **stop here and tell the user to log in** (`npm login`,
or `npm adduser` for a new account) or configure a valid auth token
(`NPM_TOKEN` env var / `.npmrc` `//registry.npmjs.org/:_authToken=...`,
common in CI) — do not attempt to authenticate on their behalf. Wait for
them to confirm they're logged in before running `npm publish`.

From the directory established in step 0:

```bash
npm run build   # if the package has a build step
npm publish
```

Unscoped package names publish public by default — no `--access public`
needed. Scoped packages (`@org/name`) meant to be public need
`--access public` explicitly.

**Verify — don't assume `npm publish` exiting 0 means it's live:**

```bash
npm view <package-name> version
```

Confirm this actually returns the version you just bumped to, not the
prior one (registries can lag briefly, and a silent partial failure is
possible). Only report the npm step as done once this matches.

**If `npm publish` fails, don't retry blindly — read what actually came
back:**

| Error | Likely cause | Recovery |
|---|---|---|
| `403 ... cannot publish over the previously published version` | The version in `package.json` wasn't actually bumped past what's live (or someone else published that version number first). | Re-check `npm view <package-name> version`, bump past it, retry. Not an auth or permissions problem — don't re-login in response to this one. |
| `402 Payment Required` | Usually a scoped package being published private on an org that needs a paid plan for private packages. | If it's meant to be public, add `--access public` and retry. If it's genuinely meant to be private, this is a billing decision — **stop and tell the user**, don't try to route around it. |
| `EOTP` / "This operation requires a one-time password" | Two-factor auth is enabled on the npm account. | **Stop and ask the user for their current 2FA code**, then retry as `npm publish --otp=<code>`. Never ask them to disable 2FA to make this easier. |
| `403 ... not in this package's collaborator list` / `E403` on an existing package | The authenticated user isn't a listed maintainer/owner of that package name. | This is an ownership/access problem, not something to script around — **stop and tell the user**, they need to be added as a collaborator (`npm owner add`) by someone who already has access, or use a different package name. |
| `401` / `ENEEDAUTH` | Not actually logged in despite `npm whoami` having passed earlier (session can expire mid-session). | Re-run `npm whoami`; if it now fails, go back to the login step above. |

## Step 3 — Publish to the official MCP Registry

(Skip this step entirely if Registry wasn't in scope per the Step 0 gate.)

One-time setup: install the `mcp-publisher` CLI. It supports more than one
login method (`mcp-publisher login --help` lists them) — use whichever
one was confirmed in the Step 0 gate (GitHub is the default this doc
assumes). Login is an interactive flow (device-code for GitHub) — it
prints a URL/code and blocks until the user approves it in a browser.
Don't assume a prior login is still valid, and don't try to complete the
browser approval on the user's behalf — run the command, then **wait for
the user to confirm they've completed the browser approval** before
moving on to `mcp-publisher publish`. (**Observed, not a documented
guarantee:** the GitHub JWT has been seen to expire after ~1hr — treat
that as a rough signal for when to expect re-login, not a hard number to
code against.)

```bash
mcp-publisher login github        # device-code flow, ~1hr JWT lifetime
```

Then, from the directory containing `server.json` (it reads from the
current directory), run the dry run — but don't chain straight into the
real publish after it:

```bash
mcp-publisher publish --dry-run
```

**Observed on at least one CLI version, not a documented guarantee:**
`--dry-run` has been seen to **not** be a true no-op — it can actually
submit the release. Because of that, treat the two commands as sequential
with a check in between, never as a fixed pair:

```bash
curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=<name>"
```

- If the version you just bumped to is **already listed** with `status:
  active`, the dry-run submitted it — you're done. Do **not** run
  `mcp-publisher publish`; it will 400 with "cannot publish duplicate
  version."
- If it's **not listed yet**, the dry-run only validated. Proceed:

```bash
mcp-publisher publish
```

Then re-run the same `curl` check above to confirm the real publish
landed — don't report this step done on the CLI's exit code alone.

**If `mcp-publisher publish` fails:**

| Error | Likely cause | Recovery |
|---|---|---|
| `400 cannot publish duplicate version` | Either the version genuinely wasn't bumped, or the dry-run above already submitted it. | Check the registry API for what's actually live; if it's already there at the right version, this isn't a failure — stop, you're done. Otherwise bump past it and retry. |
| `401 token is expired` | The device-code login session (~1hr, per the observation above) has lapsed. | Re-run `mcp-publisher login github`, wait for the user to complete the browser approval, retry. |
| Validation error naming a specific `server.json` field | The file doesn't conform to the registry schema (`https://static.modelcontextprotocol.io/schemas/...`). | Fix the specific field the error names — don't guess at unrelated fields. |
| `403` / naming/ownership error on the `name` field | `server.json`'s `name` doesn't match the authenticated identity (e.g. not namespaced to this GitHub user/org, or someone else already owns that namespace segment). | This is an identity/ownership issue, not a retry-able one — **stop and tell the user**; they need to either fix the namespace to match their own account or resolve org access. |

**Known gotcha (documented registry rule — fact, not heuristic):** if
auth is via GitHub, the `name` field in `server.json` must be namespaced
`io.github.<github-username>/...` (or a verified org equivalent) — the
registry ties naming to verified GitHub identity.

## Step 4 — Publish/update on Smithery

(Skip this step entirely if Smithery wasn't in scope per the Step 0 gate.)

Smithery's `mcp publish` command only accepts a URL (hosted/remote
servers) or an **MCPB bundle** — never a raw `npx` command. Use the
transport confirmed in the Step 0 gate to pick a path: if it's a hosted
remote HTTP endpoint, publish that URL directly and skip bundling
entirely —

```bash
smithery mcp publish https://your-server-url
```

Otherwise (local stdio, spawned via `npx`/`node`, no public URL), package
it as `.mcpb` first:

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
to complete the browser step yourself. Run it, then **stop and wait for
the user to confirm they've finished the browser login** before running
`smithery mcp publish` — note the printed "Namespace" (org-scoped) along
the way, since publish needs `<namespace>/<name>`, not just the package
name:

```bash
smithery auth login
smithery mcp publish <package-name>.mcpb -n <namespace>/<package-name>
```

**Verify — don't assume the CLI's exit code is the last word:**

```bash
curl -s "https://registry.smithery.ai/servers/<namespace>/<name>"
```

`smithery mcp search` specifically **lags** and returning nothing there is
not evidence of a failed publish — don't use it as the check. Use the
registry API above, or open
`https://smithery.ai/servers/<namespace>/<name>/releases` directly, and
confirm the version you just published actually shows up before reporting
this step done.

To republish a future version: rebuild, re-run `npm install --omit=dev` in
the bundle's dir, bump `version` in both `manifest.json` and the bundle's
`package.json`, re-pack, re-run `smithery mcp publish` (re-auth first if
the session's gone stale).

**If bundling or publish fails:**

| Error | Likely cause | Recovery |
|---|---|---|
| `mcpb validate` reports a schema error | `manifest.json` is missing a required field or has the wrong shape for a `user_config` entry. | Fix the exact field the validator names — check `references/mcpb` spec fields (`type`/`title`/`description`/`required`/`sensitive`/`default`) rather than guessing. |
| `smithery mcp publish` returns an auth/session error | The browser login session has gone stale (no fixed lifetime observed — treat any auth error here as "re-auth," not a bug). | Re-run `smithery auth login`, wait for the user to finish it, retry. |
| Publish rejected for namespace mismatch | The `-n <namespace>/<name>` flag doesn't match the namespace `smithery auth login` actually printed for this account. | Re-check the printed namespace from the login step; don't guess it from the npm package name. |
| Version conflict on republish | `version` in `manifest.json` and/or the bundle's `package.json` wasn't bumped before re-packing. | Bump both, re-pack, retry. |

## Step 5 — Other listings (one-time, not per-release, and optional)

(Skip this step entirely unless "other listings" was confirmed in scope
per the Step 0 gate — they're not part of a routine release.)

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

1. Determine setup facts (step 0): publish location/sync, live version,
   transport — don't guess.
2. Consolidated gate (end of step 0): scope, registry login method,
   transport (if not already settled), and go-ahead — asked once, together.
3. Bump `version` (patch/minor/major per semver + the actual change) and
   `server.json` if present, sync if step 0 showed a sync step exists.
4. Pre-flight checks, then `npm publish`, then verify with
   `npm view <package-name> version` — don't take a clean exit as proof.
5. If Registry was in scope: dry-run, check the registry API *before*
   deciding whether to run the plain `publish`, then verify again after.
6. If Smithery was in scope: URL-publish (remote) or MCPB bundle+publish
   (local), then verify via the registry API/releases page — not
   `smithery mcp search`, which lags.
7. If "other listings" was in scope: work through step 5's list. Otherwise
   stop here.
