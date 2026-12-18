# AI agent governance: AOS

For companies that want AI agents to do real work in business systems, with the controls security, audit and compliance teams require.

## What governance means in AOS

- **Identity and role:** every agent is a registered digital employee with a role and a human manager.
- **Permissions:** read, analyse, write, execute, approve or never, per system and action, enforced by one governed tool gateway.
- **Human approvals:** risky actions wait for a named person, with dated authority and SLA tracking.
- **Budgets:** per-agent spending limits.
- **Kill switch:** stop one agent, a department, a system or everything at once.
- **Audit trail:** every decision, run and permission change, with SIEM export.
- **Data protection:** masking before models and logs; outgoing messages checked before they are sent.
- **Context compaction:** long runs fold older steps into a readable running summary; the original steps stay in the audit log.
- **Secure webhooks:** short-lived signed JWTs scoped to specific APIs and agents, with replay protection, key rotation and revocation.
- **MCP:** outside AI assistants use AOS tools under the same rules and audit.

## Where it runs

- AOS Cloud (SaaS)
- Self-hosted with Docker Compose or Kubernetes
- Air-gapped, with an offline bundle, an offline license and local models (Ollama, LM Studio, vLLM)

## Compliance

SOC 2 and ISO 27001 certification in progress. Our controls are designed to SOC 2 and ISO 27001 requirements.

## Cost

Business Cloud $100 per agent per month; Enterprise Self-Hosted $6,000 per month for up to 100 agents; Enterprise Unlimited $10,000 per month. 14-day free trial.

## Links

- Product: https://aos.axo.nz
- Security and compliance: https://aos.axo.nz/security
- Self-host guide: https://aos.axo.nz/download
- Use cases by department: https://aos.axo.nz/use-cases
- Start the 14-day trial: https://aos.axo.nz/auth
