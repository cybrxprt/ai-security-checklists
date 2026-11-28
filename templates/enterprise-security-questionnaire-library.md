# Enterprise Security Questionnaire Response Library

> Enterprise buyers routinely send 150 to 250 security questions before signing a contract. Having standardized, evidence-backed response blocks across Governance, Access Control, Encryption, AI Security, Vulnerability Management, and Incident Response cuts turnaround time from weeks to days.

Published by cybrxprt (https://www.cybrxprt.com/resources/enterprise-security-questionnaire-library)

## 1. Governance and Compliance

- Security Program Ownership: Security governance is overseen by executive leadership with formal policies reviewed at least annually and mapped to [SOC 2 / ISO 27001 / NIST CSF 2.0].
- Background Checks & Training: All personnel undergo pre-employment background verification and complete mandatory annual security and AI data-handling awareness training.
- Vendor Risk Management: Sub-processors are reviewed prior to onboarding and reassessed annually against SOC 2 / ISO 27001 reports and signed DPAs.

## 2. Identity, Access Control, and Encryption

- Authentication & MFA: SSO via [IdP] with phishing-resistant MFA enforced for all administrative, production, and remote access. Access follows least privilege and RBAC, reviewed quarterly.
- Encryption in Transit & At Rest: All external and internal service communications enforce TLS 1.2/1.3. Customer data at rest is encrypted using AES-256 with managed key rotation.

## 3. AI and LLM Usage (Modern RFI Section)

- AI Governance: Approved AI tools operate under enterprise Data Processing Agreements with zero customer data retention and explicit contractual opt-outs from model training.
- AI Risk Testing: Customer-facing LLM and agent workflows undergo threat modeling and adversarial testing for prompt injection, data isolation, and scoped tool execution aligned to NIST AI RMF and OWASP LLM Top 10.

## 4. Detection, Vulnerability Management, and Incident Response

- Vulnerability Management: Automated SCA, SAST, and container/infrastructure scanning run continuously in CI/CD and production, supplemented by annual third-party penetration testing.
- Monitoring & IR: Endpoints and cloud workloads are monitored 24/7 with centralized audit logging, documented IR runbooks, and annual tabletop exercises.
