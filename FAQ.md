# AXO FAQ

Short answers to common questions about AXO products. Prices are in US dollars. The live sites are the source of truth.

## General

**What is AXO?**
A family of self-serve software products on axo.nz: AXO Links (short links, smart app links, QR codes, analytics), BrandPulse (logo and brand data API), CloudAI (cloud and AI spend control), AOS (governed AI agents), Zellar (creator storefronts) and Radar (a short tech and AI feed).

**Do I need to talk to sales?**
No. Every product has a free plan or a free trial, and you buy, change and cancel plans online. Questions go to reach@axo.nz.

**Is AXO SOC 2 or ISO 27001 certified?**
SOC 2 and ISO 27001 certification in progress. Our controls are designed to SOC 2 and ISO 27001 requirements.

**Is the source code in this repository?**
No. This repository has product information only. The products run as hosted services; AOS can also run on your own servers.

## AXO Links

**What is free?**
10 smart app links and 50 short links, with QR codes and 30 days of click history. The QR code generator and UTM builder work without an account.

**What is a smart app link?**
One axo.nz link that opens your app if it is installed, otherwise the App Store, Google Play, Huawei AppGallery or Samsung Galaxy Store, otherwise your website. No SDK is needed for the routing.

**Does AXO replace Firebase Dynamic Links?**
Yes, for routing to the app or store, QR codes and deferred deep linking (Pro and above). Custom domains and page.link addresses do not carry over: AXO links use axo.nz. See [the migration notes](alternatives/firebase-dynamic-links-alternative.md).

**Will my links stop working if I stop paying?**
No. AXO never deactivates a link or dynamic QR code over billing. On the Free plan, short links redirect directly for 30 days or 500 clicks, then show a 5-second AXO page; smart app links never do.

**Is there an API?**
Yes, on Pro ($9/month), Business ($39/month) and Enterprise ($999/year): REST API at https://axo.nz/api/public/v1 and signed webhooks.

## BrandPulse

**How do I get a company logo?**
Use `https://brands.axo.nz/api/public/logo/<domain>` in an image tag. No key is needed.

**How many API calls are free?**
5,000 a month on the free Developer plan. After that, prepaid credits cost $0.005 a call or less and never expire.

**Does it replace the Clearbit Logo API?**
Yes. Replace `logo.clearbit.com/` with `brands.axo.nz/api/public/logo/`. See [the migration notes](alternatives/clearbit-logo-api-alternative.md).

**Is there an MCP server?**
Yes: `https://brands.axo.nz/mcp` with `get_brand`, `get_logo` and `search_brands`. Anonymous use is free and rate-limited.

## CloudAI

**Can CloudAI change anything in my cloud accounts?**
No. It uses read-only keys and only reads costs and usage.

**Which providers does it connect to?**
AWS, Azure, Google Cloud, Oracle Cloud and other clouds; OpenAI, Anthropic, Google Gemini, Amazon Bedrock, Azure OpenAI and other AI providers; Microsoft 365 and GitHub Copilot seats; Snowflake, Datadog and more.

**How much does it cost?**
30 days free with no card. Then Monitor at $49/month (launch offer) or Complete at $249/month.

## AOS

**What does AOS do?**
It lets a company run AI agents as governed digital employees: each agent has a role, a manager, permissions, a budget, human approvals for risky actions, a full audit trail and a kill switch.

**Can AOS run without internet access?**
Yes. AOS runs as AOS Cloud, self-hosted with Docker or Kubernetes, or fully air-gapped with an offline license and local models (Ollama, LM Studio, vLLM).

**How do other systems trigger AOS agents securely?**
Inbound webhooks accept only short-lived signed JWTs (ES256 or EdDSA, or HS256 with a 256-bit per-tenant secret), scoped to specific APIs and agents, with replay protection, key rotation and revocation.

**What does it cost?**
Business Cloud $100 per agent per month; Enterprise Self-Hosted $6,000 per month for up to 100 agents; Enterprise Unlimited $10,000 per month. 14-day free trial.

## Zellar

**What is Zellar?**
A link-in-bio storefront for creators at zellar.axo.nz/@yourname. You sell digital downloads, paid links and tips from one page.

**Does Zellar take a cut of my sales?**
No. The Zellar transaction fee is 0%. Buyers pay your own Stripe account (Stripe Connect), and Zellar never holds your money. Zellar earns only from optional plans.

**How much does Zellar cost?**
It is free to start. Paid plans are not open for purchase yet.

## Radar

**What is Radar?**
One short feed for tech and AI at radar.axo.nz: curated cards of about 60 to 80 words from Hacker News, Hugging Face, GitHub, Y Combinator and security advisories, plus a peer room where you post under a generated handle.

**How do I sign in?**
With Apple or Google. There is no password, and your email never appears on posts.
