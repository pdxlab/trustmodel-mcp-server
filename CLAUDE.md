# trustmodel-mcp-server — Claude Code Context

## Repository
- **Org:** pdxlab
- **Package:** `@trustmodel/mcp-server` v0.3.0 on npm
- **Stack:** TypeScript · @modelcontextprotocol/sdk · zod · Node >=22.12.0
- **Role:** MCP server exposing 7 tools by default and 23 with an advanced profile to any MCP-compatible agent (Claude Code, Cursor, Windsurf, etc.)
- **Primary branch:** main
- **Release:** `.github/workflows/release.yml` runs on supported version tags and uses OIDC Trusted Publishing for npm and the MCP Registry — package is consumed via `npx @trustmodel/mcp-server` or as an installed MCP server

## Architecture

The server is a stdio-transport MCP process built on `@modelcontextprotocol/sdk`. Each capability is a **tool module** under `src/tools/` that exports `toolName`, `toolDescription`, `toolSchema` (zod), and a `handle*` function. Tools are registered in `src/index.ts` via `server.tool()`. Execution and authentication are tool-specific: authenticated backend operations require `TRUSTMODEL_API_KEY`; local evaluation/governance, static scans and trace capture do not. `agentcert_verify` uses a public backend endpoint without an API key. Key fingerprinting uses caller-supplied provider keys for read-only provider requests and is gated by `TRUSTMODEL_AGT_DISCOVERY_ENABLED`. Streaming sessions are disk-backed append-only JSONL files in `$TRUSTMODEL_TRACE_DIR/<trace_id>.jsonl` (default `~/.trustmodel-mcp/traces/`). Disk is authoritative; the in-memory Map is a hot cache rehydrated on cache miss, so sessions survive process restarts. `trace_start` and `trace_step` persist locally; `trace_finalize` uploads via a signed cloud-storage URL and requests an agentic evaluation. Failed uploads retain the local session for retry. After upload, finalize removes the local file even if evaluation creation fails, returning the uploaded file path for retry. The store enforces a 30-minute idle TTL and 100-session cap. Scanner tools (`src/scanner/`) detect shadow AI and perform MCP security scans against third-party server tool lists.

## Tool Inventory (7 default; 23 with advanced profiles)

Default tools: `trustmodel_evaluate_local`, `trustmodel_score`, `trustmodel_trace_start`, `trustmodel_trace_step`, `trustmodel_trace_finalize`, `trustmodel_govern`, `trustmodel_guardrails_check`.

`TRUSTMODEL_PROFILE=security|advanced|all|full` or `TRUSTMODEL_ADVANCED_TOOLS=true` exposes all 23 registered tools below. Profiles control discovery, not authorization. Trace start/step persist locally; finalize requires cloud access.

The table lists the complete advanced inventory:
| # | Tool name | Tier |
|---|---|---|
| 1 | `trustmodel_evaluate` | cloud |
| 2 | `trustmodel_score` | cloud |
| 3 | `trustmodel_credits` | cloud |
| 4 | `trustmodel_upload_trace` | cloud |
| 5 | `trustmodel_evaluate_agent` | cloud |
| 6 | `trustmodel_score_agent` | cloud |
| 7 | `trustmodel_trace_start` | local capture |
| 8 | `trustmodel_trace_step` | local capture |
| 9 | `trustmodel_trace_finalize` | cloud |
| 10 | `trustmodel_mcp_scan_server` | local static scan |
| 11 | `trustmodel_shadow_discovery_scan_paths` | local static scan; feature-gated |
| 12 | `trustmodel_redteam_evaluate` | cloud |
| 13 | `trustmodel_redteam_results` | cloud |
| 14 | `trustmodel_redteam_list_probes` | cloud |
| 15 | `trustmodel_shadowai_scan` | cloud |
| 16 | `trustmodel_shadowai_results` | cloud |
| 17 | `trustmodel_shadowai_events` | cloud |
| 18 | `trustmodel_shadow_discovery_fingerprint_keys` | provider network calls; feature-gated |
| 19 | `trustmodel_evaluate_local` | no-key local |
| 20 | `trustmodel_govern` | no-key local |
| 21 | `agentcert_issue` | cloud |
| 22 | `agentcert_verify` | public backend; no API key |
| 23 | `trustmodel_guardrails_check` | cloud |

Inactive (in `src/tools/` but not registered): `trustmodel_evaluate_cots`, `trustmodel_evaluate_mcp_server`.

## Development Conventions
- Branch naming: `feature/TRUS-NNNN-short-description` · `fix/...` · `chore/...`
- PRs required — do not push directly to main
- No secrets in code — use environment variables (see Environment Variables below)
- No `Co-Authored-By: Claude` trailers in commits
- No AI footer in PR bodies
- Node >=22.12.0 is enforced at install time by `bin/check-node.mjs`

## Key Commands
```bash
npm install          # install deps
npm run build        # tsc → dist/
npm run dev          # tsc --watch
npm test             # build + node --test tests/*.test.mjs
npm run verify:mcp-handshake # offline MCP handshake check
npm run smoke        # opt-in QA/cloud integration; requires explicit test credentials
npm run verify:guardrails   # offline stub-server guardrail contract check
npm run verify:agentcert    # sanity-check agentcert tools
npx . --help         # run the built server locally
```

## Environment Variables
```
TRUSTMODEL_API_KEY    # authenticated backend operations; not required for local/public tools
TRUSTMODEL_BASE_URL   # optional override; defaults to https://api.trustmodel.ai
TRUSTMODEL_PROFILE    # default | security | advanced | all | full
TRUSTMODEL_ADVANCED_TOOLS # true exposes all 23 tools
TRUSTMODEL_TRACE_DIR  # optional disk-backed trace directory
TRUSTMODEL_GUARDRAIL_FAIL_MODE # fail_closed (default) | fail_open
TRUSTMODEL_GUARDRAIL_TIMEOUT_MS # 1..120000; default 10000
```

## Do Not
- Commit `.env` files, API keys, signing credentials, or customer data
- Add speculative abstractions beyond what the task requires
- Push directly to main (PR required)
- Register inactive tools without confirmed backend endpoints
- Use `node-fetch` — it was intentionally dropped (TRUS-2500); use native `fetch`

## Guardrails decision boundary

Default is fail-closed. Explicit fail-open is limited to the unavailable-response/outage classes in AGENTS.md and `src/tools/guardrails.ts`; it never overrides an explicit non-allow decision, non-outage HTTP response (3xx/4xx/429), configuration error or unclassified transport failure. Preserve the detailed classification and regression tests.
