# trustmodel-mcp-server — Handoff & Status

**Last updated:** 2026-12-26
**Branch:** main @ 3e86492f07b649a3197675beaa6daac7722bea0d
**Package:** `@trustmodel/mcp-server` v0.3.0

## Current Status
v0.3.0 released (TRUS-2550). Key changes in this release cycle:
- **Guardrails fix (TRUS-2550 #62):** `trustmodel_guardrails_check` now fails open only on Aurora outages (5xx/network); previously over-broad fail-open behavior corrected to match the Python SDK contract
- **Dep hygiene (TRUS-2391 #64):** locked dependencies moved to patched versions
- **node-fetch dropped (TRUS-2500):** removed unused import; native `fetch` only
- **PR gate actions pinned (#61):** CI action versions pinned for supply-chain safety

## Open Work
- Open PRs: 13 — check with: `gh pr list --repo pdxlab/trustmodel-mcp-server`
- See also: `gh issue list --repo pdxlab/trustmodel-mcp-server --state open`

## Known Issues / Watch Items
- Two tools are inactive (in `src/tools/` but not registered): `trustmodel_evaluate_cots`, `trustmodel_evaluate_mcp_server` — backend endpoints not confirmed; do not register without a TRUS ticket
- Guardrails fail-open/fail-closed semantics are intentional and tested — do not adjust without TRUS-2550 context

## Deployment
1. Merge PR to main
2. CI runs `npm test` + `npm run smoke`
3. For a release: bump version in `package.json`, commit `chore(release): X.Y.Z (TRUS-NNNN)`, then `npm publish` (requires `developer-pdx` npm account with `@trustmodel` org access)
4. Consumers pick up the new version via `npx @trustmodel/mcp-server` or by updating their MCP server config

## Next Steps
- Resolve 13 open PRs — check for stale review requests
- Consider activating `trustmodel_evaluate_cots` once the backend endpoint is confirmed
- Bump `@modelcontextprotocol/sdk` if a new minor is available (check for breaking changes in tool registration API)
- Add regression tests for guardrails fail-open/fail-closed boundary (edge: 503 vs 403)

## Environment Variables Required
```
TRUSTMODEL_API_KEY    # cloud tools; omit for local-only mode
TRUSTMODEL_API_BASE   # optional; override API base URL
NODE_AUTH_TOKEN       # npm publish only
```
