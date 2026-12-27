# trustmodel-mcp-server — Claude Code Context

## Repository
- **Org:** pdxlab
- **Package:** `@trustmodel/mcp-server` v0.3.0 on npm
- **Stack:** TypeScript · @modelcontextprotocol/sdk · zod · Node >=22.12.0
- **Role:** MCP server exposing 23 TrustModel tools to any MCP-compatible agent (Claude Code, Cursor, Windsurf, etc.)
- **Primary branch:** main
- **Prod deploy:** `npm publish` from CI after a release commit — package is consumed via `npx @trustmodel/mcp-server` or as an installed MCP server

## Architecture

The server is a stdio-transport MCP process built on `@modelcontextprotocol/sdk`. Each capability is a **tool module** under `src/tools/` that exports `toolName`, `toolDescription`, `toolSchema` (zod), and a `handle*` function. Tools are registered in `src/index.ts` via `server.tool()`. Two tiers exist: **cloud tools** (require `TRUSTMODEL_API_KEY`; call `api.trustmodel.ai`) and **no-key local tools** (`trustmodel_evaluate_local`, `trustmodel_govern`) that run heuristic judges and policy packs entirely in-process. Streaming trace capture is implemented as local session state in `src/trace-store.ts` across three tools: `trace_start` → `trace_step` → `trace_finalize` (which uploads to signed S3 URL and auto-creates an agentic eval run). Scanner tools (`src/scanner/`) detect shadow AI and perform MCP security scans against third-party server tool lists.

## Tool Inventory (23 active)
| # | Tool name | Tier |
|---|---|---|
| 1 | `trustmodel_evaluate` | cloud |
| 2 | `trustmodel_score` | cloud |
| 3 | `trustmodel_credits` | cloud |
| 4 | `trustmodel_upload_trace` | cloud |
| 5 | `trustmodel_evaluate_agent` | cloud |
| 6 | `trustmodel_score_agent` | cloud |
| 7 | `trustmodel_trace_start` | cloud |
| 8 | `trustmodel_trace_step` | cloud |
| 9 | `trustmodel_trace_finalize` | cloud |
| 10 | `trustmodel_mcp_scan_server` | cloud |
| 11 | `trustmodel_shadow_discovery_scan_paths` | cloud |
| 12 | `trustmodel_redteam_evaluate` | cloud |
| 13 | `trustmodel_redteam_results` | cloud |
| 14 | `trustmodel_redteam_list_probes` | cloud |
| 15 | `trustmodel_shadowai_scan` | cloud |
| 16 | `trustmodel_shadowai_results` | cloud |
| 17 | `trustmodel_shadowai_events` | cloud |
| 18 | `trustmodel_shadow_discovery_fingerprint_keys` | cloud |
| 19 | `trustmodel_evaluate_local` | no-key local |
| 20 | `trustmodel_govern` | no-key local |
| 21 | `agentcert_issue` | cloud |
| 22 | `agentcert_verify` | cloud |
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
npm run smoke        # e2e/smoke.mjs — full MCP handshake smoke test
npm run verify:guardrails   # sanity-check guardrails tool against staging
npm run verify:agentcert    # sanity-check agentcert tools
npx . --help         # run the built server locally
```

## Environment Variables
```
TRUSTMODEL_API_KEY    # required for cloud tools; omit for local-only mode
TRUSTMODEL_API_BASE   # optional override; defaults to https://api.trustmodel.ai
```

## Do Not
- Commit `.env` files, API keys, signing credentials, or customer data
- Add speculative abstractions beyond what the task requires
- Push directly to main (PR required)
- Register inactive tools without confirmed backend endpoints
- Use `node-fetch` — it was intentionally dropped (TRUS-2500); use native `fetch`
