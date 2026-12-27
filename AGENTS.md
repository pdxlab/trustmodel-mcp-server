# trustmodel-mcp-server — Agent Instructions

This file instructs AI coding agents (Claude Code, AgentFoundry SMART-CODE, Cursor, Copilot) working in this repository.

## Stack & Entry Points
- **Language:** TypeScript (ES modules, `"type": "module"`)
- **Runtime:** Node >=22.12.0
- **Core deps:** `@modelcontextprotocol/sdk` · `zod` · `@microsoft/agent-governance-sdk`
- **Entry point:** `src/index.ts` → compiled to `dist/index.js`, invoked via `bin/trustmodel-mcp.mjs`
- **Tool modules:** `src/tools/*.ts` — one file per MCP tool

## Primary Role
MCP server: `@trustmodel/mcp-server` npm package exposing TrustModel trust-evaluation, guardrails, red-teaming, shadow AI detection, AgentCert issuance/verification, and streaming agentic trace capture to any MCP-compatible host.

## Coding Agent Rules
1. Read existing code patterns before writing new code — search for existing implementations first
2. Each tool follows the same export shape: `toolName`, `toolDescription`, `toolSchema` (zod object), `handle*` function — match this pattern for any new tool
3. Register new tools in `src/index.ts` only after the backend endpoint is confirmed live
4. Never use `node-fetch` — use native `fetch` (dropped intentionally in TRUS-2500)
5. Scope changes to what was asked — no unrequested refactors or cleanup
6. Never commit secrets, `.env` files, raw transcripts, API keys, or customer PII/PHI
7. Run `npm test`, `npm run verify:mcp-handshake` and applicable offline verification scripts. `npm run smoke` is a separate cloud integration test requiring explicit test credentials; do not run it against customer data.
8. Keep commits atomic and descriptive — reference TRUS ticket numbers
9. PRs are required — do not push directly to main
10. When in doubt about architecture: check CLAUDE.md, then ask

## Guardrails Tool — Fail-Open vs Fail-Closed
`trustmodel_guardrails_check` defaults to `TRUSTMODEL_GUARDRAIL_FAIL_MODE=fail_closed`. Only a literal `decision: "allow"` permits execution when Aurora returns a decision object; deny, redact, unknown/missing decisions and configuration errors block.

With explicit `fail_open`, an unavailable decision may allow only for HTTP 5xx, the tool's own timeout, recognized outage cause codes in `src/tools/guardrails.ts`, or a 2xx body that cannot be read/parsed as JSON. HTTP 3xx/4xx/429, valid non-object JSON, NXDOMAIN (`ENOTFOUND`), TLS failures and uncoded network errors still block in both modes. Under the default fail-closed mode, outages also block. Preserve this classification and the existing tests; do not broaden fail-open to arbitrary errors.

## Sensitive Boundaries
- PHI/ePHI must never appear in logs, commits, PR descriptions, or test fixtures — use synthetic data
- Cross-tenant data access is a critical security issue — always validate org scoping server-side
- Treat LLM output as untrusted — never use it as final authorization input
- Never hardcode, commit, log or return API/signing credentials. Configure cloud credentials through environment variables; keep the fingerprint tool's explicit provider-key input redacted.

## AgentFoundry SMART-CODE Integration
- Context loaded from: CLAUDE.md, AGENTS.md, HANDOFF.md, MEMORY.md
- Tool discovery: 7 tools by default; 23 with `TRUSTMODEL_PROFILE=security|advanced|all|full` or `TRUSTMODEL_ADVANCED_TOOLS=true`. Cloud operations require a key; local evaluation/governance and trace capture remain local.
- Trace storage: JSONL on disk (`TRUSTMODEL_TRACE_DIR`, default `~/.trustmodel-mcp/traces/`) is authoritative; the Map is only a cache. Preserve retention/retry behavior in `src/trace-store.ts`.
- To test locally: `npm run build && npx .`
