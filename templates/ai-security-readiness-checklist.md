# AI Security Readiness Checklist

> An AI security readiness checklist helps IT and security teams inventory shadow AI tools, block sensitive data leakage into public LLMs, harden Model Context Protocol (MCP) servers, and produce audit-ready evidence aligned with NIST AI RMF 1.0, ISO/IEC 42001, and SOC 2.

Published by cybrxprt (https://www.cybrxprt.com/resources/ai-security-readiness-checklist)

## 1. Governance and Policy (Controls 1 to 6)

Establish clear ownership and enforceable boundaries before trying to police individual tools.

- Assign a named executive owner for AI risk and governance (NIST AI RMF Govern 1.1).
- Publish a board-approved AI Acceptable Use Policy defining approved, restricted, and banned tools.
- Define data classification rules specifying which tiers (Public, Internal, Confidential, Regulated/PHI/PII) may enter AI prompts.
- Update third-party vendor intake to require Data Processing Agreements (DPAs) with zero-training guarantees.
- Add AI-specific incident scenarios (prompt injection, data leakage, model misbehavior) to your Incident Response Plan.
- Deliver quarterly staff training on AI data handling and phishing/deepfake risks.

## 2. AI Inventory and Shadow AI Discovery (Controls 7 to 13)

You cannot govern tools that IT and security do not know exist.

- Audit SSO logs (Microsoft Entra ID, Okta, Google Workspace) for OAuth grants to ChatGPT, Claude, Gemini, Otter, Fathom, and Fireflies.
- Inspect DNS, proxy, and CASB telemetry for traffic to consumer AI endpoints and coding assistants (Cursor, Windsurf, Copilot).
- Inventory embedded AI features turned on by default inside existing SaaS (CRM, ticketing, HR, and productivity suites).
- Catalog all internal LLM API keys (OpenAI, Anthropic, Azure OpenAI, Bedrock, Vertex) and map owners.
- Inventory every deployed or local Model Context Protocol (MCP) server and agent workflow.
- Document all RAG vector databases and which SharePoint, Drive, or database sources feed them.
- Maintain a live AI Risk Register scoring each system by data sensitivity and autonomy.

## 3. Data Protection and Privacy (Controls 14 to 20)

Prevent customer PII, source code, and privileged documents from leaving tenant boundaries.

- Verify enterprise zero-data-retention and no-training contractual terms for all approved AI vendors.
- Disable chat history and model training on any legacy or developer AI accounts.
- Configure DLP rules in Microsoft Purview or Google Workspace to flag PII, credentials, and source code pasted to consumer AI.
- Audit Microsoft 365 Copilot / Google Gemini permissions so assistants cannot index HR, finance, or legal SharePoint sites tenant-wide.
- Strip or redact PII before sending logs or support tickets to LLM summarization pipelines.
- Verify EU AI Act risk classification (prohibited, high-risk, limited, minimal) for customer-facing AI features.
- Maintain an auditable sub-processor list disclosing AI model providers used in product delivery.

## 4. Technical Controls, LLMs, and MCP Security (Controls 21 to 27)

Traditional perimeter firewalls do not stop prompt injection or over-scoped agent tool calls.

- Separate system instructions from untrusted user input and retrieved RAG documents.
- Enforce document-level access control at vector retrieval time so RAG queries respect user permissions.
- Scope MCP server credentials to least privilege; replace shared admin or production DB tokens with read-only scoped tokens.
- Require human-in-the-loop confirmation for destructive or external agent actions (writes, emails, payments, SQL mutations).
- Pin and verify MCP tool definitions to detect tool-poisoning mutations in descriptions or schemas.
- Validate and sanitize LLM outputs before passing them to SQL queries, shells, browsers, or downstream APIs.
- Rate-limit and monitor LLM API endpoints for prompt extraction, denial-of-wallet, and anomalous token spikes.

## 5. Testing, Monitoring, and Audit Evidence (Controls 28 to 32)

Prove to auditors, cyber insurers, and enterprise buyers that controls work in practice.

- Run adversarial prompt injection, jailbreak, and RAG extraction testing before releasing AI features.
- Log all agent and MCP tool invocations with user identity, timestamp, tool name, and parameters.
- Review AI vendor SOC 2 / ISO 27001 / ISO 42001 reports annually.
- Pre-write standardized answers for enterprise buyer AI security questionnaires.
- Re-run AI discovery quarterly to catch newly adopted SaaS and shadow AI tools.
