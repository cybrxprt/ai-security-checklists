# MCP Security Hardening Guide

> Model Context Protocol (MCP) servers connect LLMs directly to databases, APIs, and internal tools. Hardening MCP in production requires least-privilege tool scoping, signed/pinned tool schemas, strict human-in-the-loop gates for mutations, read-only database roles, network isolation, and immutable per-user tool-call audit logs.

Published by cybrxprt (https://www.cybrxprt.com/resources/mcp-security-hardening-guide)

## 1. Why Default MCP Deployments Are High Risk

Most early MCP servers were built for local developer convenience and later promoted into shared workflows. When an LLM connects to an MCP server with broad credentials, any indirect prompt injection inside an email, ticket, web page, or code repository can hijack the agent's tool calls.

- Unscoped credentials: MCP servers running with shared admin API keys or read/write production database strings.
- Tool poisoning: Malicious instructions hidden inside third-party MCP tool descriptions or parameter schemas.
- Confused deputy: The LLM acts with the MCP server's elevated permissions rather than the invoking user's permissions.
- Zero auditability: No log tying a specific user prompt to the resulting SQL query, API call, or file write.

## 2. Production Hardening Checklist

| Control Area | Insecure Default | Hardened Production Standard |
| --- | --- | --- |
| Authentication | Static shared API key in `.env` | Per-user OAuth 2.1 / short-lived scoped tokens propagated to backend |
| Database Access | Production `postgres` / `sa` user | Read-only replica user with row-level security and query allowlists |
| Tool Inventory | Dynamic unverified npm/PyPI MCP packages | Pinned versions, cryptographic hashes, reviewed tool descriptions |
| Mutations / Writes | Autonomous execution on model output | Mandatory human confirmation step + policy engine gate before write/delete |
| Network & Runtime | Host network access, local filesystem | Containerized sandbox, egress allowlist, no arbitrary shell execution |
| Observability | Stdout logs only | Structured JSON audit log (user, session, tool, args, result) shipped to SIEM |

## 3. Defending Against Indirect Prompt Injection and Tool Poisoning

- Maintain an explicit allowlist of approved MCP servers and tools; block arbitrary community servers on developer workstations via endpoint/MDM policy.
- Treat all tool outputs (web fetches, Jira tickets, emails, database rows) as untrusted data, never as executable instructions.
- Separate read-only retrieval tools from state-changing action tools into distinct MCP servers with separate trust boundaries.
- Red-team every MCP-connected workflow against OWASP LLM Top 10 and MITRE ATLAS before exposing it to staff or customers.
