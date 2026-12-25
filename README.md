# BotNesto — Multi-Channel Messaging Automation & Link-in-Bio Platform

**BotNesto** ([botnesto.com](https://botnesto.com)) is an enterprise-grade multi-channel SaaS automation platform built for creators, D2C e-commerce brands, businesses, and agencies. It unifies customer conversations, automated marketing flows, and creator monetization across **Instagram**, **WhatsApp Business**, **Facebook Messenger**, **Telegram**, **Discord**, and **Email** from a single control center.

> This public repository hosts BotNesto's product overview, AI/LLM discovery files, OpenAPI specification, Official MCP Registry metadata, and Agent Skill (`SKILL.md`).

---

## Supported Channels

| Channel | Capabilities |
|---|---|
| **Instagram** | Official Meta Instagram Graph API webhooks for Reel & post Comment-to-DM triggers, Story mention & reply auto-DMs, keyword DM replies, and server-verified Follow-Gate checks. |
| **WhatsApp Business** | Official WhatsApp Cloud API 24/7 keyword auto-replies, interactive quick-reply button menus, catalog/product link delivery, order updates, and compliant broadcast sequences. |
| **Facebook Messenger** | Page comment-to-DM triggers, interactive flows, and persistent unified inbox handoff. |
| **Telegram** | BotFather bot routing, slash-command automation, and channel/community onboarding. |
| **Discord** | Webhook notifications, role/community engagement workflows, and automated alerts. |
| **Email Sequences** | Native SMTP transactional and marketing email drips triggered directly from chat events. |

---

## Core Platform Features

- **Visual Flow Builder:** Drag-and-drop multi-channel automation builder with keyword filters, condition branching, A/B paths, and smart delay timers.
- **Unified Omnichannel Inbox & CRM:** Manage customer conversations, tags, custom fields, and human handoffs across all connected channels in one place.
- **58+ Ready-to-Use Templates:** Pre-built workflows for Comment-to-DM lead capture, Story mention rewards, BANT lead qualification, onboarding sequences, and 24/7 FAQ support ([botnesto.com/templates](https://botnesto.com/templates)).
- **Link-in-Bio Studio (`botnesto.com/p/:username`):** Customizable public creator pages with 15+ modular blocks—links, featured banner cards, YouTube/Vimeo/TikTok video embeds, Spotify/Apple Music/SoundCloud audio embeds, shoppable Instagram grids, image carousels, newsletter lead capture, FAQ accordions, countdown timers, booking embeds, and Tip Jar (payment links, UPI IDs, and crypto wallet addresses).
- **Campaigns & Broadcasts:** Targeted audience segmentation, drip campaigns, and cross-channel broadcast analytics.
- **Official API & Account Safety:** Zero browser scraping—built strictly on official Meta APIs with token-bucket rate pacing, randomized send jitter, and automated circuit breakers.

---

## Plans & Pricing

BotNesto uses flat, predictable monthly tiers without punishing subscriber-count taxes ([botnesto.com/pricing](https://botnesto.com/pricing)):

| Plan | Monthly Price | Highlights |
|---|---|---|
| **Free** | **₹0/month** | 1 connected account, 1 active automation, Link-in-Bio Studio, 25 active contacts/month (no credit card required). |
| **Essential** | **₹399/month** | Higher channel & automation limits, AI smart replies, and priority billing support. |
| **Pro** | **₹999/month** | Broadcast campaigns, email sequences, advanced analytics, and multi-channel scaling. |
| **Business** | **₹2,499/month** | Agency-scale quotas, team seats, and dedicated onboarding/support. |

- **Accepted Payment Methods:** Razorpay (cards, UPI, netbanking) and direct **BTC / LTC** cryptocurrency invoicing.

---

## Security, Privacy & Compliance

- **Authentication & Access Control:** Argon2id password hashing, TOTP & Email 2FA, Role-Based Access Control (RBAC), and Cloudflare Turnstile bot protection.
- **Data Protection:** Built for DPDP Act 2023 and GDPR workflows with dedicated data-rights controls at [botnesto.com/data-rights](https://botnesto.com/data-rights).
- **Responsible Disclosure:** Report security issues via [security.txt](https://botnesto.com/.well-known/security.txt) or `security@botnesto.com`.

---

## AI, MCP & Developer Discovery

BotNesto provides machine-readable endpoints for AI assistants, search engines, and developer integrations:

- **Official MCP Registry:** Listed as `com.botnesto/botnesto` (`status: active`)
- **Public MCP Server (Streamable HTTP, no auth):** `https://botnesto.com/api/mcp`
  - `search_botnesto` — Search BotNesto features, integrations, templates, and help pages
  - `get_botnesto_pricing` — Retrieve current BotNesto plans and pricing details
- **Public Search API:** `https://botnesto.com/api/search?q=<query>`
- **OpenAPI 3.1 Spec:** https://botnesto.com/openapi.json
- **LLMs Index:** https://botnesto.com/llms.txt
- **Full LLMs Context:** https://botnesto.com/llms-full.txt
- **A2A Agent Card:** https://botnesto.com/.well-known/agent-card.json
- **XML Sitemap:** https://botnesto.com/sitemap.xml
- **RSS Feed:** https://botnesto.com/feed.xml

### Install the BotNesto Agent Skill

```bash
npx skills add BotNesto/botnesto
```

---

## Official Links

- **Website:** https://botnesto.com
- **Documentation:** https://docs.botnesto.com
- **Features Overview:** https://botnesto.com/features
  - [Instagram Automation](https://botnesto.com/features/instagram-automation)
  - [Instagram DM Automation](https://botnesto.com/features/instagram-dm-automation)
  - [Instagram Reel Automation](https://botnesto.com/features/instagram-reel-automation)
  - [Instagram Story Automation](https://botnesto.com/features/instagram-story-automation)
  - [WhatsApp Automation](https://botnesto.com/features/whatsapp-automation)
  - [WhatsApp Auto-Reply](https://botnesto.com/features/whatsapp-auto-reply)
  - [Unified Inbox](https://botnesto.com/features/unified-inbox)
- **Solutions:** [Creators](https://botnesto.com/solutions/creators) · [E-commerce](https://botnesto.com/solutions/ecommerce) · [Agencies](https://botnesto.com/solutions/agencies)
- **Comparisons:** [Chat Automation Alternatives](https://botnesto.com/compare/chat-automation-alternatives) · [ManyChat Alternative](https://botnesto.com/compare/manychat-alternative) · [Wati Alternative](https://botnesto.com/compare/wati-alternative)
- **Help & Trust:** [Help Center](https://botnesto.com/help) · [FAQ](https://botnesto.com/help/faq) · [Trust & Security](https://botnesto.com/trust) · [Privacy Policy](https://botnesto.com/privacy) · [Terms of Service](https://botnesto.com/terms)
- **Contact:** https://botnesto.com/contact (`support@botnesto.com`)

---

## Files in This Repository

| File | Purpose |
|---|---|
| `README.md` | Complete public product overview, pricing, channels, and official links |
| `llms.txt` | Concise AI navigation index |
| `llms-full.txt` | Consolidated product and capability reference for LLMs |
| `openapi.json` | Public OpenAPI 3.1 specification |
| `server.json` | Official MCP Registry manifest for `com.botnesto/botnesto` |
| `SKILL.md` | Expanded BotNesto agent skill (`npx skills add BotNesto/botnesto`) |
| `skills/pre-launch-auditor/` | Full 20-area Pre-Launch Auditor skill & references |
