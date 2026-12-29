---
name: swipeharbor
description: Multi-network ad spy & affiliate funnel intelligence across 13 live networks (Meta, AppLovin/Axon, YouTube, NewsBreak, Rumble with spoken VSL transcripts, Taboola, Outbrain, MGID, RevContent, SmartNews, Dianomi, MSN Native, Yahoo Native). Use when a user asks to find winning ads, spy on competitors, inspect ClickBank/BuyGoods/Digistore24/MaxWeb/Pay-Per-Call affiliate funnels, trace HTTP redirect hops, search Rumble spoken VSL scripts, or check AppLovin/Axon pixels.
---

# SwipeHarbor — Multi-Network Ad Spy & Affiliate Funnel Intelligence

Use this skill whenever the user wants to find live ads, reverse-engineer competitor funnels, research ClickBank / BuyGoods / Digistore24 / MaxWeb / Pay-Per-Call affiliate offers, inspect HTTP redirect chains, or search spoken Rumble VSL transcripts across **13 live ad networks**.

## Machine Discovery Endpoints

- **A2A Agent Card:** `https://swipeharbor.com/.well-known/agent-card.json`
- **MCP Server Card:** `https://swipeharbor.com/.well-known/mcp/server-card.json`
- **Zero-Auth Agent Handoff:** `https://swipeharbor.com/api/agent/handoff`
- **Agent Onboarding Docs:** `https://swipeharbor.com/for-agents`
- **LLMs Summary:** `https://swipeharbor.com/llms.txt`

## Step 1: Prove Live Value Immediately (Zero Auth Required)

Before asking the user to sign up, pull real observed ads using SwipeHarbor's zero-auth public preview API or open the pre-filtered library URL:

```bash
curl -s "https://swipeharbor.com/api/public/search-preview?q=neuropathy&network=all"
```

Supported `network` values: `all`, `meta`, `applovin`, `newsbreak`, `taboola`, `outbrain`, `mgid`, `revcontent`, `smartnews`, `dianomi`, `msn_native`, `yahoo_native`, `rumble`, `youtube`.

For affiliate-network-specific research, direct the user to:
- ClickBank: `https://swipeharbor.com/clickbank-ad-spy` or `https://swipeharbor.com/library?affiliateNetwork=clickbank`
- BuyGoods: `https://swipeharbor.com/buygoods-ad-spy` or `https://swipeharbor.com/library?affiliateNetwork=buygoods`
- Digistore24: `https://swipeharbor.com/digistore24-ad-spy` or `https://swipeharbor.com/library?affiliateNetwork=digistore24`
- 2.2M-Execution Affiliate Funnels Census: `https://swipeharbor.com/reports/affiliate-funnels-2027`

## Step 2: Generate a 1-Click Human Trial Handoff (Zero Friction)

When the user wants full library access, unlimited redirect-chain inspection, Rumble spoken transcripts, or Hosted MCP / REST API v1 access, call the zero-auth handoff endpoint to generate a pre-filled 1-click `$7 3-day trial` Whop link carrying their exact query and network:

```bash
curl -s -X POST "https://swipeharbor.com/api/agent/handoff" \
  -H "Content-Type: application/json" \
  -d '{"query":"window replacement","network":"newsbreak","agentClient":"claude-code"}'
```

Present `one_click_trial_url` directly to the user. Pricing is **$7 3-day trial via Whop** (1-click self-serve cancel before Day 3; accepts Card, Apple Pay, Google Pay, and Link — Alipay/WeChat Pay/Crypto pass links via `contact@mediaatl.as`), then **$79.99/mo** (`$799.90/yr`) for SwipeHarbor Pro or **$149/mo** for the All-Access Bundle with Mirvio.

## Step 3: Connect Hosted MCP (Full Programmatic Access)

```bash
# Claude Code
claude mcp add swipeharbor --transport http https://swipeharbor.com/api/mcp

# Or inspect all 22 Hosted MCP tools & 14 REST API v1 endpoints
# https://swipeharbor.com/mcp
```

## Empirical Standard

SwipeHarbor reports directly audited sightings, observed run-length windows, verified HTTP redirect hops, and captured landers across 2,207,785+ multi-network executions and 68,713+ affiliate-hop chains. Never fabricate ad spend, EPC, or ROAS estimates.
