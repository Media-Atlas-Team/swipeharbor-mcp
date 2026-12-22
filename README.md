# SwipeHarbor MCP (`v1.5.0`)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.swipeharbor%2Fswipeharbor%20v1.5.0-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers/com.swipeharbor%2Fswipeharbor/versions)
[![SwipeHarbor MCP connector](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor/badges/score.svg)](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor)
[![Chrome Extension v1.8.0](https://img.shields.io/badge/Chrome%20Extension-v1.8.0%20Store%20%26%20Funnel%20X--Ray-16a34a)](https://chromewebstore.google.com/detail/swipeharbor-save-ads-and/amhpaiflbdngkpenmdlbdchgkfkfilka)

Search **13 live searchable ad networks** — **AppLovin / Axon**, **Meta (Facebook & Instagram Ads)**, **NewsBreak**, **SmartNews**, **YouTube**, **Rumble** (with timed spoken English video ad transcripts), **Taboola**, **Outbrain / Teads**, **MGID**, **RevContent**, **MSN Native**, **Yahoo Native**, and **Dianomi** — directly from your AI assistant across **13 Hosted MCP tools**, **6 built-in workflow prompts**, and **3 taxonomy/workflow resources**.

Read live market & funnel trends, ad copy, observation dates, sightings, headline swipe banks, spoken Rumble video ad hooks, **AppLovin / Axon DTC video funnels & eCPM hints**, **Domain Pulse**, **Funnel Audit** signals, **Brand & `/xray/<domain>` Dossiers**, agency scaling prospects, Mirvio production handoff briefs, and HTTP-verified redirect chains & landing pages inside Claude, ChatGPT, Cursor, VS Code, Grok, or Gemini.

This repository contains public documentation and connection manifests (`server.json`, `smithery.yaml`, `glama.json`) for the hosted service operated by **Media Atlas**. It contains no server implementation or self-hosted package.

- **Server URL:** `https://swipeharbor.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.0 (`swipeharbor:mcp`, `offline_access`) or Bearer account token (`shmcp_...`)
- **Official MCP Registry:** [`com.swipeharbor/swipeharbor` (`v1.5.0`)](https://registry.modelcontextprotocol.io/v0.1/servers/com.swipeharbor%2Fswipeharbor/versions)
- **Glama Connector:** [glama.ai/mcp/connectors/com.swipeharbor/swipeharbor](https://glama.ai/mcp/connectors/com.swipeharbor/swipehar)
- **Smithery Manifest:** [`smithery.yaml`](./smithery.yaml)
- **Setup & Docs:** [swipeharbor.com/mcp](https://swipeharbor.com/mcp) · **Account Connections:** [swipeharbor.com/account#mcp](https://swipeharbor.com/account#mcp)
- **AppLovin / Axon Ad Intelligence Radar:** [swipeharbor.com/applovin-ads](https://swipeharbor.com/applovin-ads) · `GET https://swipeharbor.com/api/public/applovin-axon`
- **Chrome Extension `v1.8.0` (1-Click Store & Funnel X-Ray):** [Chrome Web Store](https://chromewebstore.google.com/detail/swipeharbor-save-ads-and/amhpaiflbdngkpenmdlbdchgkfkfilka) · [Extension Hub](https://swipeharbor.com/extensions)
- **Public Offer & Domain X-Ray Dossiers:** `https://swipeharbor.com/xray/<domain>` · [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup) · [Free Funnel Audit](https://swipeharbor.com/tools/funnel-audit)
- **Public Domain Pulse API:** `GET https://swipeharbor.com/api/public/domain-pulse?domain=<domain>`
- **Live 13-Network Market & Funnel Benchmarks (`1.2M+` creatives):** [swipeharbor.com/benchmarks](https://swipeharbor.com/benchmarks)
- **Network & Switch Hubs:** [AppLovin / Axon Ads](https://swipeharbor.com/applovin-ads) · [Meta / Facebook Ad Spy](https://swipeharbor.com/facebook-ad-spy) · [NewsBreak Ads](https://swipeharbor.com/newsbreak-ads) · [Outbrain / Teads Ad Spy](https://swipeharbor.com/outbrain-ad-spy) · [Migration Playbooks (`/switch`)](https://swipeharbor.com/switch) · [Plans & Pro Trial](https://swipeharbor.com/plans)

## Coverage, Chrome Extension v1.8.0 & Pricing

- **13 live searchable ad networks:** **AppLovin / Axon**, **Meta (Facebook & Instagram)**, **NewsBreak**, **SmartNews**, **YouTube**, **Rumble**, **Taboola**, **Outbrain / Teads**, **MGID**, **RevContent**, **MSN Native**, **Yahoo Native**, and **Dianomi** (`1.2M+` tracked creatives including `560K+` raw / `242K+` canonical Meta concepts and `6,692+` AppLovin/Axon MAX creatives + `1,339` verified Axon DTC pixel brands). *(TikTok paid library is coming soon.)*
- **Spoken Video Ad Transcripts:** Timed English spoken video transcripts (`searchIn=transcript` and `includeScriptHooks=true`) cover **Rumble video ads only** (`13,475+` transcripts; strict separation between upstream auction **Video Ads** and destination **VSL** landing pages).
- **Chrome Extension `v1.8.0` (1-Click Store & Funnel X-Ray):** Free MV3 extension ([Chrome Web Store](https://chromewebstore.google.com/detail/swipeharbor-save-ads-and/amhpaiflbdngkpenmdlbdchgkfkfilka)) adding zero-permission-expansion **Store & Funnel X-Ray** on any Shopify, Funnelish, Cartpanda, CheckoutChamp, ClickBank, BuyGoods, or advertorial/VSL landing page — detecting checkout rails, ad pixels, VSL players (`VTurb`, `Vidalytics`, `Wistia`), and linking straight to live 13-network `/xray/<domain>` dossiers and permanent Meta Ad Library Forever-Links (free tier: 50 saved Meta ads / 100 MiB) + Google Ads Transparency CSV export.
- **Domain Pulse, Funnel Audit & `/xray/<domain>` Dossiers:** Query public **Domain Pulse** (`GET /api/public/domain-pulse`), run a zero-login **Funnel Audit** at [swipeharbor.com/tools/funnel-audit](https://swipeharbor.com/tools/funnel-audit), share public `/xray/<domain>` receipts, or pull full cross-network **Brand Dossiers** (`get_brand_dossier`) with HTTP-verified redirect hops, captured landing pages, and checkout/VSL fingerprints.
- **Pricing (Whop billing):** Start with a **3-day Pro trial** at [swipeharbor.com/plans](https://swipeharbor.com/plans), then **$79.99/mo Pro** (or **$66.66/mo billed $799.90/yr**), **$149/mo All-Access Bundle** (SwipeHarbor Pro + [Mirvio Studio](https://mirvio.ai)), or **$299/mo 5-Seat Agency**. Hosted MCP (13 tools, 6 prompts, 3 resources) and **7 REST API v1 endpoints** are included with Pro at no extra fee.
- **Evidence boundaries:** Observation dates, sightings, and run-day spans reflect when SwipeHarbor observed an ad. They do not prove continuous delivery, ad spend, conversions, ROAS, or profit. Tools read stored evidence only and make no third-party AI calls on your behalf.

## Connect

### Claude, ChatGPT, Grok, and Gemini (OAuth 2.0)

Add a remote custom MCP connector named `SwipeHarbor` with URL `https://swipeharbor.com/mcp` and sign in through the SwipeHarbor OAuth consent screen.

- [Claude guide](examples/claude-desktop-or-connector.md)
- [ChatGPT guide](examples/chatgpt-connector.md)

### Cursor

Create an account token under [MCP connections](https://swipeharbor.com/account#mcp). Export it as `SWIPEHARBOR_MCP_TOKEN`, copy [cursor-mcp.json](examples/cursor-mcp.json) into `.cursor/mcp.json`, and restart Cursor.

### VS Code

Create an account token under [MCP connections](https://swipeharbor.com/account#mcp). Copy [vscode-mcp.json](examples/vscode-mcp.json) into `.vscode/mcp.json`, select **Start**, and enter the token in the private prompt.

### Smithery & Other Streamable HTTP Clients

This repository includes [`smithery.yaml`](./smithery.yaml) and [`server.json`](./server.json) for automated remote Streamable HTTP indexing. Set the server URL to `https://swipeharbor.com/mcp` and authenticate via OAuth discovery or `Authorization: Bearer <token>`. The same URL serves the setup page on `GET` and MCP JSON-RPC on `POST`.

## Tools (13)

The 13 tools below match the live `tools/list` response on `https://swipeharbor.com/mcp` (10 read-only research & handoff tools and 3 account-scoped workspace write tools):

| Tool | Access | Purpose |
|---|---|---|
| `search_ads` | Read-only | Search all 12 live indexed networks (`platform=all` or a single network incl. `meta`, `newsbreak`, `msn_native`, `yahoo_native`) by keyword, format, category, sort (`newest`, `longest_running`, `most_seen`), `minDays`, `minSightings`, `dedupeHeadlines`, `includeScriptHooks`, `searchIn=transcript\|landing\|destination`, `domain`, or `sameMediaAs`. |
| `get_ad_evidence` | Read-only | Read full stored evidence for a single ad: text, advertiser, category provenance, sightings, observation dates, previews, Rumble spoken video ad transcript slices, and device context. |
| `get_funnel` | Read-only | Read the recorded destination path for an ad, keeping declared links separate from observed redirect hops, captured landing pages, and explicit unavailable steps. |
| `compare_ads` | Read-only | Compare recorded evidence for 2–4 distinct ads side by side, optionally including Rumble spoken transcripts and hook slices (`includeTranscripts=true`). |
| `research_groups` | Read-only | Group ads by advertiser (`kind=advertiser`) or landing domain (`kind=destination`) and inspect creatives inside a chosen brand or domain group. |
| `get_brand_dossier` | Read-only | Read a cross-network **Brand Dossier** by advertiser slug or landing domain: network distribution, inferred funnel stack, and redirect chains. |
| `find_scaling_prospects` | Read-only | Rank active advertisers with agency and pay-per-call prospecting opportunities scored from observed channel mix and creative formats. |
| `build_mirvio_handoff_brief` | Read-only | Generate sanitized 1-click SwipeHarbor-to-Mirvio Studio production handoff links (VSL Breakdown, Script Diff, and Video Masher) plus a structured brief. |
| `list_saved_ads` | Read-only | List your saved ads and collections, optionally filtered by `collectionId`. |
| `list_watchlists` | Read-only | List your saved competitor or keyword watchlists with unread alert counts and optional alert matches (`includeAlerts=true`). |
| `save_ad` | Workspace write | Save an ad to your library and optionally file it into a collection with notes. |
| `remove_saved_ad` | Workspace write | Remove an ad from a collection or from your saved ads. |
| `manage_watchlist` | Workspace write | Create or delete a competitor or keyword watchlist, or mark watchlist alerts read/unread. |

## Built-in Prompts (6)

Discoverable via `prompts/list`:

- `write_headlines` — Draft original native headlines grounded in live high-frequency ad data.
- `write_video_script` — Draft an original 30–45s video script grounded in spoken Rumble video ad hooks.
- `advertorial_blueprint` — Map an original advertorial structure from observed ad-to-landing funnels.
- `competitor_teardown` — Group and compare an advertiser or landing domain across networks, hooks, and funnels.
- `daily_watchlist_briefing` — Summarize unread alerts across your saved watchlists.
- `landing_page_teardown` — Break down observed landing page positioning, bridge copy, and offer structure.

## Built-in Resources (3)

Discoverable via `resources/list`:

- `swipeharbor://taxonomy/platforms` — Live 12-network coverage and capabilities.
- `swipeharbor://taxonomy/categories` — Valid category and subcategory slugs for exact filtering.
- `swipeharbor://guide/workflows` — End-to-end research workflows for media buyers, telehealth, ecommerce, affiliate, and agency teams.

## Access and Limits

Unauthenticated `initialize`, `ping`, `tools/list`, `prompts/list`, and `resources/list` support discovery. Tool calls require an active SwipeHarbor Pro membership (including active `$0` 3-day Pro trials). OAuth uses `openid`, `email`, `offline_access`, and `swipeharbor:mcp`.

- [Protected resource metadata](https://swipeharbor.com/.well-known/oauth-protected-resource)
- [Authorization server metadata](https://swipeharbor.com/.well-known/oauth-authorization-server/api/auth)

Pro includes **2,000 tool calls per month** (setup and discovery requests do not count). Account tokens expire after 30 days without use; you can keep up to five active tokens and revoke any connection at `/account#mcp` or `/oauth/connections`. HTTP 429 returns the reset timing when a limit is reached.

## Privacy, Support, and License

Read the [privacy policy](https://swipeharbor.com/privacy) and [terms](https://swipeharbor.com/terms). Contact `partners@swipeharbor.com` or `contact@mediaatl.as` for partnerships and support. Never put credentials, account notes, or customer data in a public issue.

The MIT license covers these repository files. It does not grant free access to the hosted service or rights to third-party ad content.
