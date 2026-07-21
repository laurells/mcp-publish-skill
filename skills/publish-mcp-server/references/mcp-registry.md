# Official MCP Registry — setup detail and failure recovery

Referenced from Step 3 of `SKILL.md`. Load this file for `mcp-publisher`
setup detail or when a specific error came back from `mcp-publisher publish`.

## Setup and login detail

One-time setup: install the `mcp-publisher` CLI. It supports more than one
login method (`mcp-publisher login --help` lists them) — use whichever one
was confirmed in the Step 0 gate (GitHub is the default this skill
assumes). Login is an interactive flow (device-code for GitHub) — it
prints a URL/code and blocks until the user approves it in a browser.
Don't assume a prior login is still valid, and don't try to complete the
browser approval on the user's behalf — run the command, then wait for
the user to confirm they've completed the browser approval before moving
on to `mcp-publisher publish`.

**Observed, not a documented guarantee:** the GitHub JWT has been seen to
expire after ~1hr — treat that as a rough signal for when to expect
re-login, not a hard number to code against.

`mcp-publisher` reads `server.json` from the current directory, so run it
from wherever that file lives.

## If `mcp-publisher publish` fails

| Error | Likely cause | Recovery |
|---|---|---|
| `400 cannot publish duplicate version` | Either the version genuinely wasn't bumped, or the dry-run already submitted it (see the dry-run check in `SKILL.md` Step 3). | Check the registry API for what's actually live; if it's already there at the right version, this isn't a failure — stop, you're done. Otherwise bump past it and retry. |
| `401 token is expired` | The device-code login session (~1hr, per the observation above) has lapsed. | Re-run `mcp-publisher login github`, wait for the user to complete the browser approval, retry. |
| Validation error naming a specific `server.json` field | The file doesn't conform to the registry schema (`https://static.modelcontextprotocol.io/schemas/...`). | Fix the specific field the error names — don't guess at unrelated fields. |
| `403` / naming/ownership error on the `name` field | `server.json`'s `name` doesn't match the authenticated identity (e.g. not namespaced to this GitHub user/org, or someone else already owns that namespace segment). | This is an identity/ownership issue, not a retry-able one — stop and tell the user; they need to either fix the namespace to match their own account or resolve org access. |

## Documented registry rule (fact, not heuristic)

If auth is via GitHub, the `name` field in `server.json` must be
namespaced `io.github.<github-username>/...` (or a verified org
equivalent) — the registry ties naming to verified GitHub identity.
