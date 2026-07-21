# npm publish — pre-flight detail and failure recovery

Referenced from Step 2 of `SKILL.md`. Load this file when you need the
rationale behind a pre-flight check or a specific `npm publish` error came
back.

## Why each pre-flight check matters

- **`git status`** — uncommitted changes mean the tarball you're about to
  publish won't match what's in version control. If it's dirty, stop and
  ask whether to commit first; don't publish out of sync with git.
- **`npm test` / `npm run lint`** — only run these if `package.json`'s
  `scripts` actually defines them; don't invent a command that doesn't
  exist. If either fails, stop — don't publish on red.
- **`npm pack --dry-run`** — lists every file that would actually ship.
  Read the output, not just the exit code: check for a missing `dist/`
  (forgot to build), an accidentally-included `.env`/`node_modules`/`.git`,
  or anything the package's `files` field should have excluded.

## Auth detail

If `npm whoami` errors, the user needs to log in (`npm login`, or
`npm adduser` for a new account) or configure a valid auth token
(`NPM_TOKEN` env var / `.npmrc` `//registry.npmjs.org/:_authToken=...`,
common in CI). Do not attempt to authenticate on their behalf — wait for
them to confirm they're logged in before running `npm publish`.

Unscoped package names publish public by default — no `--access public`
needed. Scoped packages (`@org/name`) meant to be public need
`--access public` explicitly.

## If `npm publish` fails, don't retry blindly — read what actually came back

| Error | Likely cause | Recovery |
|---|---|---|
| `403 ... cannot publish over the previously published version` | The version in `package.json` wasn't actually bumped past what's live (or someone else published that version number first). | Re-check `npm view <package-name> version`, bump past it, retry. Not an auth or permissions problem — don't re-login in response to this one. |
| `402 Payment Required` | Usually a scoped package being published private on an org that needs a paid plan for private packages. | If it's meant to be public, add `--access public` and retry. If it's genuinely meant to be private, this is a billing decision — stop and tell the user, don't try to route around it. |
| `EOTP` / "This operation requires a one-time password" | Two-factor auth is enabled on the npm account. | Stop and ask the user for their current 2FA code, then retry as `npm publish --otp=<code>`. Never ask them to disable 2FA to make this easier. |
| `403 ... not in this package's collaborator list` / `E403` on an existing package | The authenticated user isn't a listed maintainer/owner of that package name. | This is an ownership/access problem, not something to script around — stop and tell the user; they need to be added as a collaborator (`npm owner add`) by someone who already has access, or use a different package name. |
| `401` / `ENEEDAUTH` | Not actually logged in despite `npm whoami` having passed earlier (session can expire mid-session). | Re-run `npm whoami`; if it now fails, go back to the login step. |
