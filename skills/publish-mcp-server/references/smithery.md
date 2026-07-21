# Smithery — bundling detail and failure recovery

Referenced from Step 4 of `SKILL.md`. Load this file for MCPB manifest
detail or when bundling/publish actually fails.

## Bundling a local stdio server

Assemble a bundle dir containing:
- built output (e.g. `dist/`)
- `node_modules/` (production deps only: `npm install --omit=dev`)
- `package.json`
- `manifest.json` at the bundle root

`manifest.json` needs:
- `server.type: "node"` (or the relevant runtime), `entry_point` +
  `mcp_config.args` pointing at the built entry file
- `user_config` entries for each required env var, referenced in
  `mcp_config.env` as `"${user_config.<key>}"`
- `"sensitive": true` on any secret-like config field, so Smithery masks
  it in prompts

```bash
npx @anthropic-ai/mcpb validate manifest.json
npx @anthropic-ai/mcpb pack . <package-name>.mcpb
```

`smithery auth login` opens a browser-based login (not device-code) and
blocks until the user completes it there — don't assume a session from an
earlier run is still valid, and don't try to complete the browser step
yourself. Run it, then wait for the user to confirm they've finished the
browser login before running `smithery mcp publish` — note the printed
"Namespace" (org-scoped) along the way, since publish needs
`<namespace>/<name>`, not just the package name.

## Republishing a future version

Rebuild, re-run `npm install --omit=dev` in the bundle's dir, bump
`version` in both `manifest.json` and the bundle's `package.json`,
re-pack, re-run `smithery mcp publish` (re-auth first if the session's
gone stale).

## If bundling or publish fails

| Error | Likely cause | Recovery |
|---|---|---|
| `mcpb validate` reports a schema error | `manifest.json` is missing a required field or has the wrong shape for a `user_config` entry. | Fix the exact field the validator names — check the MCPB spec fields (`type`/`title`/`description`/`required`/`sensitive`/`default`) rather than guessing. |
| `smithery mcp publish` returns an auth/session error | The browser login session has gone stale (no fixed lifetime observed — treat any auth error here as "re-auth," not a bug). | Re-run `smithery auth login`, wait for the user to finish it, retry. |
| Publish rejected for namespace mismatch | The `-n <namespace>/<name>` flag doesn't match the namespace `smithery auth login` actually printed for this account. | Re-check the printed namespace from the login step; don't guess it from the npm package name. |
| Version conflict on republish | `version` in `manifest.json` and/or the bundle's `package.json` wasn't bumped before re-packing. | Bump both, re-pack, retry. |
