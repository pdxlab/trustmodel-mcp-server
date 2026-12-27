# trustmodel-mcp-server — Persistent Memory

## Key Architecture Decisions
- **Two-tier tool model:** cloud tools require `TRUSTMODEL_API_KEY` and call `api.trustmodel.ai`; local tools (`trustmodel_evaluate_local`, `trustmodel_govern`) run entirely in-process with no key required. This split is intentional for free/offline use cases.
- **Streaming trace capture via local state:** `trace_start` → `trace_step` → `trace_finalize` maintains a session map in `src/trace-store.ts` (in-memory, single-process). Finalize serializes the full trace, uploads via signed URL, then auto-triggers an agentic eval run on aurora-gateway.
- **Guardrails fail-open only on outage (TRUS-2550):** fail-open is scoped exclusively to 5xx/network errors from Aurora. Any other non-`allow` decision blocks. This matches the Python SDK contract and must not drift.

## Critical Conventions
- **No node-fetch** — was dropped in TRUS-2500. Use native `fetch`. Any PR reintroducing it will break CI.
- **Register tools in `src/index.ts` only after backend is live** — `trustmodel_evaluate_cots` and `trustmodel_evaluate_mcp_server` are in `src/tools/` but intentionally not registered; activating them without a confirmed endpoint causes runtime errors for all users.
- **npm publish requires `developer-pdx` npm account** with `@trustmodel` org write access — do not publish from personal accounts or the OSS `karlmehta/trustmodel` repo (different package, would not collide here, but wrong account).

## Related Repos
- **pdxlab/aurora-gateway** — Django REST API (`api.trustmodel.ai`); all cloud tool endpoints live here. MCP server is a thin client over it.
- **pdxlab/trustmodel-python-sdk** — Python SDK (`trustmodel` on PyPI); guardrails and eval APIs should stay behaviorally in sync with this server's equivalents.
- **pdxlab/cosmic-vector** — React console at `app.trustmodel.ai`; surfaces TrustScore results that the MCP server produces via agentic eval runs.
