# trustmodel-mcp-server — Persistent Memory

## Key Architecture Decisions
- **Profiles and authorization:** seven tools are advertised by default and all 23 with an advanced profile. Profile selection does not grant API access.
- **Authorization is tool-specific:** authenticated backend calls require `TRUSTMODEL_API_KEY`. Local evaluation/governance, static scans and trace capture need no key; public `agentcert_verify` is a network call without authentication. Advanced profiles do not waive these boundaries.
- **Disk-backed traces:** JSONL under `TRUSTMODEL_TRACE_DIR` (default `~/.trustmodel-mcp/traces/`) is authoritative; the Map is a rehydrating cache. Preserve restart, retry, cleanup and idle-TTL behavior in `src/trace-store.ts`.
- **Guardrails default closed:** `TRUSTMODEL_GUARDRAIL_FAIL_MODE=fail_closed`; explicit fail-open applies only to the unavailable-response/outage cases in AGENTS.md and `src/tools/guardrails.ts`. It never overrides a non-allow decision, configuration error, non-outage HTTP response (3xx/4xx/429) or unclassified transport error.

## Critical Conventions
- **No node-fetch** — was dropped in TRUS-2500. Use native `fetch`. Any PR reintroducing it will break CI.
- **Register tools in `src/index.ts` only after backend is live** — `trustmodel_evaluate_cots` and `trustmodel_evaluate_mcp_server` are in `src/tools/` but intentionally not registered; activating them without a confirmed endpoint causes runtime errors for all users.
- **Release workflow owns publishing:** use `.github/workflows/release.yml` with its version/tag/artifact checks and OIDC Trusted Publishing. Do not replace it with local publishing credentials.

## Related Repos
- **pdxlab/aurora-gateway** — Django REST API (`api.trustmodel.ai`); all cloud tool endpoints live here. MCP server is a thin client over it.
- **pdxlab/trustmodel-python-sdk** — Python SDK (`trustmodel` on PyPI); guardrails and eval APIs should stay behaviorally in sync with this server's equivalents.
- **pdxlab/cosmic-vector** — React console at `app.trustmodel.ai`; surfaces TrustScore results that the MCP server produces via agentic eval runs.
