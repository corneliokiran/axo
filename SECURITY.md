# Security at AXO

This is a high-level overview of how AXO products protect your data.

## Principles

- **Least privilege.** Products ask only for the access they need. CloudAI uses read-only access to billing data. AOS agents act only within the permissions you grant.
- **Your data stays yours.** Each customer's data is kept separate from every other customer's.
- **No secrets in the open.** Keys and connection secrets are encrypted when stored.
- **Encrypted in transit.** All products are served over HTTPS only, with modern security headers.
- **Privacy by default.** Optional cookies and analytics are used only with your consent. Fonts are served from our own domains.
- **Accountability.** Sign-ins and important actions are logged. AOS keeps a full audit trail of every agent action and supports exporting activity to your own security tools.

## Sign-in

Sign in with an email one-time code, Google or Apple, depending on the product. One-time codes expire quickly. AOS also supports single sign-on with your company's identity provider.

## Running AOS in your own network

AOS can run on your own servers, including networks with no internet access. In air-gapped mode it refuses outbound internet connections. It has a built-in check that lists any setting that would still need the internet.

## Reporting a vulnerability

Email **reach@axo.nz** with the product, what you found and the steps to reproduce it. Please do not disclose the issue publicly until we have fixed it. Please do not include real customer data in your report.
