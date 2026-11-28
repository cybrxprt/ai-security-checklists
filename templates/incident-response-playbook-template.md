# Incident Response Playbook Template

> An effective Incident Response Playbook pre-defines severity tiers, first-60-minute containment actions, out-of-band escalation contacts, forensic evidence preservation rules, and statutory breach notification clocks (such as HIPAA's 60-day rule and PIPEDA's real-risk-of-significant-harm standard) before an attack occurs.

Published by cybrxprt (https://www.cybrxprt.com/resources/incident-response-playbook-template)

## 1. First 60 Minutes Checklist (All Severity 1 Incidents)

- Do NOT power off or wipe compromised machines before capturing volatile memory or preserving EDR telemetry.
- Activate out-of-band incident bridge (Signal/dedicated bridge, never compromised corporate email/Slack).
- Engage your retained Incident Response partner (cybrxprt 24/7 line: +1-437-374-0761), legal counsel, and cyber insurer.
- Record T0 (detection time), initial indicators, affected hosts, and every containment action with UTC timestamps.

## 2. Scenario Runbook: Ransomware / Lateral Movement

- Isolate affected endpoints via EDR network containment immediately; disable compromised AD/Entra accounts and revoke active sessions.
- Block external C2 IPs/domains and close exposed remote access (RDP, VPN appliances, RMM tools).
- Verify integrity of immutable / offline backups before any restoration.
- Identify initial access vector (exposed RDP, stolen VPN credentials, phishing, supply chain) before bringing hosts back online.

## 3. Scenario Runbook: Business Email Compromise (BEC)

- Revoke all OAuth tokens and active refresh sessions in Entra ID / Google Workspace, then reset passwords and re-enroll MFA.
- Audit mailbox rules, hidden forwarding rules, transport rules, and newly registered MFA devices.
- Notify finance immediately to freeze or recall any pending wire transfers via bank fraud desks.
- Preserve unified audit logs (UAL) to determine which emails or attachments were accessed for breach notification assessment.

## 4. Scenario Runbook: AI, LLM, and MCP Incidents

- Disable or revoke API keys and scoped tokens for the affected MCP server or agent immediately.
- Quarantine poisoned RAG documents or malicious prompt/tool definitions and capture exact prompt/tool-call logs.
- Assess whether customer PII, PHI, or proprietary code was returned in model outputs or transmitted to third-party endpoints.

## 5. Regulatory Notification Matrix

| Regime | Trigger | Timeline | Action |
| --- | --- | --- | --- |
| PIPEDA (Canada) | Breach creating 'real risk of significant harm' | As soon as feasible | Notify OPC, affected individuals, and keep 24-month breach log |
| PHIPA (Ontario) | Unauthorized collection, use, or disclosure of PHI | At first reasonable opportunity | Notify individuals and IPC Ontario per statutory criteria |
| HIPAA (US) | Impermissible use/disclosure of unsecured PHI | Within 60 days of discovery | Four-factor risk assessment; notify individuals and HHS OCR |
| OSFI B-13 (Canada) | Material technology or cyber incident at FRFI | Initial notice within 24 hours | Follow OSFI incident reporting guidance and update cadence |
