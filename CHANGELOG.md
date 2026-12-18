# Changelog

All notable changes to the DomainSense MCP server manifests and Agent Skill are documented here.

## [2.0.0] - 2026-12-18

Version 2.0 replaces Stripe session IDs with `status_ref`. Remove private fields from checkout requests and request approval before sending `confirm_intent`.

The free domain report includes observable acquisition readiness (vintage, expiry horizon, EPP transfer locks, DNIB TLD context), observation count, and latest timestamp. Payment status is limited to the approved plan and whether payment was recorded for its link.

### Hardened (`2026-12-18`)
- Hardened MCP input parsing and structured error recovery across `domainsense_lookup_domain`, `domainsense_compare_domains` (accepts array or comma-separated strings), `domainsense_search_tlds` (case-insensitive/slug category aliases + safe limit validation), `domainsense_get_tld_info` (full-domain detection with `suggested_tld`), and `tools/call` (strict plain-object argument validation + `available_tools` recovery list).
- Documented the flat `$20` 24-Hr Domain Diligence Check (`0%` closing fee, `100%` credited toward `$149` Concierge) in `domainsense_list_plans` and `/api/v1/plans`.

## [1.0.0] - 2026-12-12

### Added
- Live zero-auth Streamable HTTP MCP server at `https://domainsense.org/mcp` (protocol `2025-03-26` & `2024-11-05`) with 8 tools, 4 resources, and 3 prompts:
  - `domainsense_lookup_domain`
  - `domainsense_compare_domains`
  - `domainsense_search_tlds`
  - `domainsense_get_tld_info`
  - `domainsense_market_pulse`
  - `domainsense_list_plans`
  - `domainsense_create_checkout`
  - `domainsense_check_order_status`
- Programmatic Agent Checkout REST API (`POST /api/v1/agent/checkout`, `GET /api/v1/agent/orders/:sessionId`, `GET /api/v1/plans`).
- Full Agentic Web discovery on `domainsense.org`: `/llms.txt`, `/llms-full.txt`, `/openapi.json`, `/server.json`, `/.well-known/mcp/server-card.json`, `/.well-known/api-catalog`, `/.well-known/ai-catalog.json`, `/.well-known/agent-skills/index.json`, Markdown content negotiation (`Accept: text/markdown`), and WebMCP (`navigator.modelContext`).
- Multi-client auto-discovery manifests (`server.json`, `.claude-plugin/*`, `.cursor-plugin/*`, `.codex-plugin/*`, `plugin.json`, `mcp.json`, `.mcp.json`, `glama.json`, `skills/domainsense/SKILL.md`).
