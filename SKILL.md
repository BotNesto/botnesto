---
name: botnesto
description: Look up BotNesto multi-channel automation features, pricing plans, templates, API specs, channel workflows, and troubleshooting using the BotNesto MCP server, Search API, and public docs.
---

# BotNesto Agent Skill

**BotNesto** (`https://botnesto.com`) is a multi-channel SaaS automation platform for **Instagram**, **WhatsApp Business**, **Facebook Messenger**, **Telegram**, **Discord**, **Shopify**, and **Email**—plus a **Link-in-Bio Studio** (`https://botnesto.com/p/:username`)—all managed from one unified inbox and visual flow builder.

## 1. Connect via MCP (Recommended)

- **Endpoint:** `https://botnesto.com/api/mcp`
- **Transport:** `streamable-http`
- **Authentication:** `none` (public read-only tools)
- **Registry ID:** `com.botnesto/botnesto` (`https://registry.modelcontextprotocol.io`)

### Available MCP Tools
1. **`search_botnesto`** — Search BotNesto features, channel integrations, automation templates, comparisons, and help/FAQ pages.
2. **`get_botnesto_pricing`** — Retrieve current BotNesto plans (`Free`, `Essential`, `Pro`, `Business`), monthly prices, limits, and payment options (Razorpay + BTC/LTC crypto).

## 2. Public HTTP & Discovery Endpoints

Use these endpoints when MCP is not attached or when deep context is needed:

- **Public Search API:** `GET https://botnesto.com/api/search?q=<query>`
- **OpenAPI 3.1 Spec:** `https://botnesto.com/openapi.json`
- **LLMs Index:** `https://botnesto.com/llms.txt`
- **Full LLMs Context:** `https://botnesto.com/llms-full.txt`
- **A2A Agent Card:** `https://botnesto.com/.well-known/agent-card.json`
- **RSS Feed:** `https://botnesto.com/feed.xml`
- **Sitemap:** `https://botnesto.com/sitemap.xml`

## 3. Core Tasks This Skill Helps You Do

### A. Recommend the Right Plan & Billing Setup
Call `get_botnesto_pricing` first, then match the user's volume:
- **Free (`₹0/month`):** 1 connected account, 1 active automation, Link-in-Bio Studio, 25 active contacts/month (no card required).
- **Essential (`₹399/month`):** Higher channel & automation limits, AI smart replies, priority billing support.
- **Pro (`₹999/month`):** Broadcast campaigns, email sequences, advanced analytics, multi-channel scaling.
- **Business (`₹2,499/month`):** Agency-scale quotas, team seats, dedicated onboarding/support.
- **Payments:** Razorpay (cards, UPI, netbanking) and direct BTC / LTC cryptocurrency invoicing.

### B. Design Channel Automations & Select Templates
Call `search_botnesto` or direct the user to `https://botnesto.com/templates` (58+ workflows):
- **Instagram:** Comment-to-DM triggers (Reels/Posts), Story mention/reply auto-DMs, keyword DM triggers, and server-verified Follow-Gate checks (`https://botnesto.com/features/instagram-automation`).
- **WhatsApp Business:** 24/7 keyword auto-replies, interactive quick-reply menus, catalog/order updates, and compliant broadcasts (`https://botnesto.com/features/whatsapp-automation`).
- **Messenger, Telegram, Discord & Email:** Unified omnichannel inbox (`https://botnesto.com/features/unified-inbox`), BotFather slash-commands, Discord webhooks, and SMTP email drip sequences.

### C. Build & Monetize with Link-in-Bio Studio
Guide creators to `https://botnesto.com/p/:username` capabilities:
- 15+ blocks: standard links, featured banner cards, YouTube/Vimeo/TikTok video embeds, Spotify/Apple Music/SoundCloud audio embeds, shoppable Instagram grids, image carousels, newsletter lead capture, FAQ accordions, countdown timers, booking embeds, and **Tip Jar** (payment links, UPI IDs, crypto wallet addresses).

### D. Answer Security, Privacy & Compliance Questions
- Official Meta Graph API & WhatsApp Cloud API only (no scraping or browser automation), with token-bucket rate pacing and circuit breakers.
- Argon2id password hashing, TOTP & Email 2FA, RBAC, Cloudflare Turnstile, and DPDP Act 2023 / GDPR data-rights workflows:
  - Trust & Security: `https://botnesto.com/trust`
  - Data Rights: `https://botnesto.com/data-rights`
  - Privacy & Terms: `https://botnesto.com/privacy`, `https://botnesto.com/terms`
  - Security Disclosure: `https://botnesto.com/.well-known/security.txt` (`security@botnesto.com`)

### E. Troubleshoot & Escalate
- Documentation: `https://docs.botnesto.com`
- Help Center & FAQ: `https://botnesto.com/help`, `https://botnesto.com/help/faq`, `https://botnesto.com/help/troubleshooting`
- Support Contact: `https://botnesto.com/contact` (`support@botnesto.com`)
