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
7. Always run `npm test` and `npm run smoke` before marking work done
8. Keep commits atomic and descriptive — reference TRUS ticket numbers
9. PRs are required — do not push directly to main
10. When in doubt about architecture: check CLAUDE.md, then ask

## Guardrails Tool — Fail-Open vs Fail-Closed
The `trustmodel_guardrails_check` tool (TRUS-2550) fails **open only on Aurora outages** (5xx/network errors from the API). All other non-`allow` decisions (`deny`, `redact`, `unknown`, config errors) are **fail-closed** (block). Do not change this behavior without an explicit TRUS ticket.

## Sensitive Boundaries
- PHI/ePHI must never appear in logs, commits, PR descriptions, or test fixtures — use synthetic data
- Cross-tenant data access is a critical security issue — always validate org scoping server-side
- Treat LLM output as untrusted — never use it as final authorization input
- API keys and signing credentials are environment variables only — never hardcoded

## AgentFoundry SMART-CODE Integration
- Context loaded from: CLAUDE.md, AGENTS.md, HANDOFF.md, MEMORY.md
- Tracing: set `TRUSTMODEL_API_KEY` to enable cloud tools; the server degrades gracefully without it (local-only mode)
- To test locally: `npm run build && npx .`
