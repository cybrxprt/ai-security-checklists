# AI Acceptable Use Policy Template

> An AI Acceptable Use Policy (AUP) defines which generative AI and coding tools employees may use, what data classifications are prohibited from public models, how AI-generated code and outputs must be reviewed, and how shadow AI or data-leak incidents are reported.

Published by cybrxprt (https://www.cybrxprt.com/resources/ai-acceptable-use-policy-template)

## 1. Purpose and Scope

This policy establishes mandatory rules for the safe, legal, and ethical use of Generative AI, Large Language Models (LLMs), coding assistants, and autonomous AI agents across [Company Name]. It applies to all employees, contractors, consultants, and third parties accessing company systems or data.

## 2. Tool Approval Tiers

| Tier | Definition | Examples | Rule |
| --- | --- | --- | --- |
| Approved Enterprise | Contracted by [Company Name] with DPA and zero-training terms | Enterprise ChatGPT, M365 Copilot, Claude Enterprise | Permitted for Public, Internal, and approved Confidential data |
| Restricted / Engineering | Reviewed by Security with tenant-scoped settings | GitHub Copilot Enterprise, approved IDE assistants | Permitted for non-secret source code only; indexing off unless approved |
| Prohibited | Free/consumer tiers or unvetted AI apps without DPA | Personal ChatGPT, unapproved meeting bots, unknown browser plugins | Strictly prohibited for any company data, PII, or source code |

## 3. Data Classification Rules

- Strictly Prohibited in Any External Consumer AI: Customer PII, Protected Health Information (PHI), payment card data (CHD), credentials/API keys, M&A/legal privilege documents, and proprietary trade secrets.
- Confidential / Internal Data: May only be entered into Approved Enterprise tools configured with zero data retention and SSO.
- Public Data: Permitted across approved tools for research, drafting, and summarization.

## 4. Software Engineering, Agents, and MCP Rules

- Never paste production secrets, `.env` files, customer database exports, or private keys into any AI chat or IDE prompt.
- All AI-generated code must pass standard peer review, SAST/SCA scanning, and license checks before merging.
- Employees may not connect internal databases, Slack, email, or production APIs to local MCP servers or third-party AI agents without written Security approval.
- Autonomous agents performing external writes (sending customer emails, modifying production data, financial transactions) require human-in-the-loop approval.

## 5. Output Verification, Bias, and Copyright

- Staff remain personally accountable for the accuracy of all AI-assisted deliverables, legal citations, financial figures, and customer communications.
- Do not represent unverified AI outputs as independently verified facts in client reports or regulatory filings.
- High-impact decisions affecting hiring, credit, healthcare, or customer eligibility require documented human review.

## 6. New Tool Requests and Incident Reporting

- Submit new AI tool or SaaS AI-feature requests to Security/IT for vendor DPA and privacy review before onboarding.
- If confidential data, PII, or credentials are accidentally pasted into an unapproved AI tool, report immediately to [security@company.com] so access can be revoked and risk assessed.
- Policy compliance is reviewed annually and verified during SOC 2 / ISO 27001 / ISO 42001 audits.
