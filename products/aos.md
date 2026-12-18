# AOS: Autonomous Organization OS

**Deploy AI agents as governed digital employees.** [aos.axo.nz](https://aos.axo.nz/?utm_source=github&utm_medium=repo&utm_campaign=axo_public)

## What it does

Each AI agent gets a role, a manager, a budget and clear permissions: read, analyse, write, execute, approve or never. AOS enforces them on every action.

- **Human approvals** for risky actions, with time-limited authority given by named people.
- **Full audit trail** of what each agent read, decided and did, with a step-by-step replay.
- **Governed agents:** every action passes approvals, per-agent budgets and an instant kill switch for one agent, a department or the whole organisation.
- **Data protection:** card numbers, bank details, IDs and secrets are masked or blocked on the way in and out. Outgoing messages are checked for leaks before they are sent.
- **Connects to enterprise systems:** Salesforce, SAP, Oracle, Microsoft 365, Workday, ServiceNow, databases and more. Every connection goes through one governed gateway.
- **Built-in MCP server:** outside AI assistants use AOS tools under the same rules and audit.
- **Context compaction:** long agent runs fold older steps into a structured summary (goal, decisions, facts, open tasks, tool results). You can read it while the run is going; the original steps stay in the audit log.
- **Secure webhooks:** other systems start agents with short-lived signed JWTs, limited to the APIs and agents you choose, with replay protection, key rotation and revocation.
- **Bring your own models:** choose a model per organisation or per agent, including models you host yourself. AOS finds Ollama, LM Studio and vLLM servers in your network.
- **Security operations:** send activity to your SIEM, alert your on-call team and keep connection secrets in your own vault.
- **Single sign-on and roles** with your identity provider (Entra ID, Okta, Google Workspace, Keycloak and other OIDC providers).
- Available in English, Arabic, French, Spanish, German and more.

## Compliance

SOC 2 and ISO 27001 certification in progress. Our controls are designed to SOC 2 and ISO 27001 requirements.

## Who it's for

Operations, finance, HR, procurement and IT leaders who want AI agents to do real work inside company systems, with the control and evidence that security and compliance teams require.

## Deployment options

| Option | What you get |
|--------|--------------|
| **AOS Cloud (SaaS)** | Hosted by AXO. Sign up and start in minutes. |
| **On-premises** | Runs on your own servers or private cloud with Docker. Your data stays in your network. |
| **Air-gapped** | For networks with no internet access. Delivered as an offline bundle with a licence that is checked on your server. AOS can be set to refuse every outbound connection to the internet. It works with AI models you host inside your network. |

## Plans

14-day free trial. You buy, change and cancel plans online. See [pricing](https://aos.axo.nz/pricing?utm_source=github&utm_medium=repo&utm_campaign=axo_public), the [security page](https://aos.axo.nz/security?utm_source=github&utm_medium=repo&utm_campaign=axo_public) and [self-hosting](https://aos.axo.nz/download?utm_source=github&utm_medium=repo&utm_campaign=axo_public).

## Get started

[Start the 14-day free trial](https://aos.axo.nz/auth?utm_source=github&utm_medium=repo&utm_campaign=axo_public)

Questions: reach@axo.nz
