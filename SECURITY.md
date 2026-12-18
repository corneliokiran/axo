# Security at AXO

This is a high-level overview of how AXO products protect your data.

## Principles

- **Least privilege.** Products ask only for the access they need. CloudAI uses read-only access to billing data. AOS agents act only within the permissions you grant.
- **Your data stays yours.** Each customer's data is kept separate from every other customer's.
- **No secrets in the open.** Keys and connection secrets are encrypted when stored.
- **Encrypted in transit.** All products are served over HTTPS only, with modern security headers.
- **Privacy by default.** Optional cookies and analytics are used only with your consent. Fonts are served from our own domains.
- **Accountability.** Sign-ins and important actions are logged. AOS keeps a full audit trail of every agent action and supports exporting activity to your own security tools.

## Compliance

SOC 2 and ISO 27001 certification in progress. Our controls are designed to SOC 2 and ISO 27001 requirements.

## Sign-in

Sign in with an email one-time code, Google or Apple, depending on the product. One-time codes expire quickly. AOS also supports single sign-on with your company's identity provider.

## Running AOS in your own network

AOS can run on your own servers, including networks with no internet access. In air-gapped mode it refuses outbound internet connections. It has a built-in check that lists any setting that would still need the internet, and it can find model servers (Ollama, LM Studio, vLLM) running inside your network.

## Webhooks into AOS

Other systems can start AOS agents only with short-lived signed tokens (JWT, ES256 or EdDSA, or HS256 with a 256-bit secret per credential). Each token works once, expires within 5 minutes and is limited to the APIs and agents an admin chose. Keys can be rotated or revoked at any time. Every call is rate limited and logged, and the agent's work still goes through approvals, budgets and the kill switch.

## Reporting a vulnerability

Email **reach@axo.nz** with the product, what you found and the steps to reproduce it. Please do not disclose the issue publicly until we have fixed it. Please do not include real customer data in your report.
