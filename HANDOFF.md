# trustmodel-mcp-server — Handoff & Status

**Last updated:** 2026-12-26
**Branch:** main @ 3e86492f07b649a3197675beaa6daac7722bea0d
**Package:** `@trustmodel/mcp-server` v0.3.0

## Current Status
v0.3.0 released (TRUS-2550). Key changes in this release cycle:
- **Guardrails fix (TRUS-2550 #62):** `trustmodel_guardrails_check` now defaults to fail-closed; explicit fail-open is restricted to the documented unavailable-response/outage classes; previously over-broad fail-open behavior corrected to match the Python SDK contract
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
1. Merge reviewed changes after required checks pass.
2. Keep `package.json`, lockfile, `server.json` and manifest versions aligned; use the supported `vX.Y.Z` tag format on reviewed main code.
3. `.github/workflows/release.yml` verifies/tests the artifact on supported Node runtimes and publishes the verified artifact to npm and the MCP Registry with OIDC Trusted Publishing. Follow `PUBLISHING.md`; local npm credentials are not part of the release procedure.
4. Consumers update their installed package or MCP configuration after release.

## Next Steps
- Resolve 13 open PRs — check for stale review requests
- Consider activating `trustmodel_evaluate_cots` once the backend endpoint is confirmed
- Bump `@modelcontextprotocol/sdk` if a new minor is available (check for breaking changes in tool registration API)
- Preserve existing guardrail classification and regression tests (`tests/guardrails*.test.mjs`); use the precise contract in AGENTS.md and `src/tools/guardrails.ts`.

## Environment Variables Required
```
TRUSTMODEL_API_KEY    # cloud tools; omit for local-only mode
TRUSTMODEL_BASE_URL   # optional; override API base URL
TRUSTMODEL_PROFILE   # default | security | advanced | all | full
TRUSTMODEL_TRACE_DIR # optional local JSONL directory
```
