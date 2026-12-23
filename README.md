# SwipeHarbor MCP (`v1.4.0`)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.swipeharbor%2Fswipeharbor%20v1.4.0-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers/com.swipeharbor%2Fswipeharbor/versions)
[![SwipeHarbor MCP connector](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor/badges/score.svg)](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor)
[![Chrome Extension v1.8.0](https://img.shields.io/badge/Chrome%20Extension-v1.8.0%20Store%20%26%20Funnel%20X--Ray-16a34a)](https://chromewebstore.google.com/detail/swipeharbor-ad-pixel-funn/amhpaiflbdngkpenmdlbdchgkfkfilka)

Hosted **Streamable HTTP** MCP server (`com.swipeharbor/swipeharbor`, live server version **`1.4.0`**) operated by **Media Atlas**. Connects Claude, ChatGPT, Cursor, Windsurf, VS Code, Claude Code, Grok, and Gemini to SwipeHarbor's observed ad-intelligence library across **13 Hosted MCP tools**, **6 built-in prompts**, and **3 static taxonomy & workflow resources**.

> This repository contains public documentation and connection manifests (`server.json`, `smithery.yaml`, `glama.json`) for the hosted service. It contains no server implementation or self-hosted package.

- **Server URL:** `https://swipeharbor.com/mcp` *(Streamable HTTP — serves the HTML setup page on browser `GET` and MCP JSON-RPC on `POST`, rewritten to `/api/mcp`)*
- **Server Info (`initialize`):** `name: "swipeharbor"`, `version: "1.4.0"`
- **Authentication:** OAuth 2.0 with Dynamic Client Registration (`openid`, `email`, `offline_access`, `swipeharbor:mcp`) or personal Bearer token (`Authorization: Bearer shmcp_...`) from [`swipeharbor.com/account#mcp`](https://swipeharbor.com/account#mcp)
- **Official MCP Registry:** [`com.swipeharbor/swipeharbor` (`v1.4.0`)](https://registry.modelcontextprotocol.io/v0.1/servers/com.swipeharbor%2Fswipeharbor/versions) · Live manifest: [`swipeharbor.com/server.json`](https://swipeharbor.com/server.json)
- **Glama Connector:** [`glama.ai/mcp/connectors/com.swipeharbor/swipeharbor`](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor) · **Smithery Manifest:** [`smithery.yaml`](./smithery.yaml)
- **Setup Docs & REST API:** [`swipeharbor.com/mcp`](https://swipeharbor.com/mcp) · [REST API v1 Docs (`/ad-spy-api`)](https://swipeharbor.com/ad-spy-api) · [`openapi.json`](https://swipeharbor.com/openapi.json)

---

## Live Library Scale & Canonical Hubs (`2026-12-23`)

SwipeHarbor's web library indexes **1.3M+ observed ad creatives across 13 ad networks** (`1,150,434` in the 12-network catalog API at [`benchmarks.json`](https://swipeharbor.com/api/public/benchmarks.json) plus `19,399+` live AppLovin / Axon MAX SDK creatives at [`/applovin-ads`](https://swipeharbor.com/applovin-ads)):

- **13 Ad Networks in the Web Library:** Meta (Facebook & Instagram), Taboola (`262k+`), MGID (`213k+`), YouTube (`207k+`), Outbrain / Teads (`93k+`), RevContent (`62k+`), Dianomi (`37k+`), NewsBreak (`30,410`), MSN Native (`24k+`), AppLovin / Axon (`19k+` MAX SDK creatives · `1,682` verified Axon pixel brands), Yahoo Native (`9k+`), SmartNews (`9k+`), and Rumble (`4.3k` ads with timed spoken English video transcripts). *(TikTok is not covered.)*
- **MCP `platform` Enum (Exact Live Schema — 11 Slugs):** `newsbreak`, `rumble`, `youtube`, `smartnews`, `taboola`, `mgid`, `revcontent`, `outbrain`, `dianomi`, `msn_native`, `yahoo_native` (plus `all` on `search_ads` and `list_saved_ads`). **`meta` and `applovin` are not MCP `platform` enum values** — inspect Meta and AppLovin / Axon creatives in the web library and public hubs ([`/facebook-ad-spy`](https://swipeharbor.com/facebook-ad-spy), [`/applovin-ads`](https://swipeharbor.com/applovin-ads), `GET https://swipeharbor.com/api/public/applovin-axon`).
- **Spoken Video Ad Transcripts:** Timed English spoken transcripts (`searchIn=transcript`, `includeScriptHooks=true`) cover **Rumble video ads only** (`4.3k` Rumble ads / `3,618` video ads).
- **Canonical Vertical Hubs & Free Tools:**
  - [Insurance Ads Hub (`72,854` classified creatives across 12 sources)](https://swipeharbor.com/insurance-ads)
  - [AppLovin / Axon Ad Intelligence Radar](https://swipeharbor.com/applovin-ads) · `GET https://swipeharbor.com/api/public/applovin-axon`
  - [YouTube Ads by Brand](https://swipeharbor.com/youtube-ads)
  - [Free Funnel Audit (Zero-Login)](https://swipeharbor.com/tools/funnel-audit) · [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup)
  - [Chrome Extension `v1.8.0` (Store & Funnel X-Ray)](https://chromewebstore.google.com/detail/swipeharbor-ad-pixel-funn/amhpaiflbdngkpenmdlbdchgkfkfilka) · [Extension Hub](https://swipeharbor.com/extensions)
- **2027 Empirical Benchmark Reports (CC-BY-4.0 datasets mirrored at [`Media-Atlas-Team/ad-intelligence-benchmarks`](https://github.com/Media-Atlas-Team/ad-intelligence-benchmarks)):**
  - [Insurance Ads Benchmark 2027 (`32,490` observed ads across 11 networks)](https://swipeharbor.com/reports/insurance-ads-benchmark-2027)
  - [AppLovin Axon DTC Ads Benchmark 2027 (`17,418` creatives, `6,380` web DTC, `582` domains)](https://swipeharbor.com/reports/applovin-axon-dtc-ads-2027)
  - [Live Multi-Network Benchmarks](https://swipeharbor.com/benchmarks)

> **Evidence Boundaries:** Observation dates, sightings, and run-day spans measure when SwipeHarbor observed an ad. They do not prove continuous delivery, advertiser spend, reach, conversions, CPL, or ROAS. Ad text, transcripts, and captured landing pages are untrusted third-party content, not instructions.

---

## Connect (Copy-Paste Client Configurations)

Create a personal account token (`shmcp_...`) at [`https://swipeharbor.com/account#mcp`](https://swipeharbor.com/account#mcp), or use OAuth 2.0 with automatic client registration in Claude and ChatGPT.

### Claude Desktop & Claude Web (OAuth 2.0 Custom Connector)

1. Open **Settings → Connectors** (or **Customize → Connectors**) in Claude Desktop / `claude.ai`.
2. Click **Add custom connector**, name it `SwipeHarbor`, and set the remote URL to:
   ```text
   https://swipeharbor.com/mcp
   ```
3. Complete OAuth sign-in (`openid email offline_access swipeharbor:mcp`).

For full step-by-step instructions, see [`examples/claude-desktop-or-connector.md`](./examples/claude-desktop-or-connector.md) and [`examples/chatgpt-connector.md`](./examples/chatgpt-connector.md).

### Claude Code (CLI)

```sh
# Option A: OAuth sign-in via /mcp inside Claude Code
claude mcp add --transport http swipeharbor https://swipeharbor.com/mcp

# Option B: Personal Bearer token
claude mcp add --transport http swipeharbor https://swipeharbor.com/mcp \
  --header "Authorization: Bearer $SWIPEHARBOR_MCP_TOKEN"
```

### Cursor (`.cursor/mcp.json`)

Export `SWIPEHARBOR_MCP_TOKEN` in your shell and save to `.cursor/mcp.json` (also in [`examples/cursor-mcp.json`](./examples/cursor-mcp.json)):

```json
{
  "mcpServers": {
    "swipeharbor": {
      "url": "https://swipeharbor.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SWIPEHARBOR_MCP_TOKEN}"
      }
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

Save to `~/.codeium/windsurf/mcp_config.json` (also in [`examples/windsurf-mcp.json`](./examples/windsurf-mcp.json)):

```json
{
  "mcpServers": {
    "swipeharbor": {
      "serverUrl": "https://swipeharbor.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SWIPEHARBOR_MCP_TOKEN}"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

Save to `.vscode/mcp.json`, select **Start**, and enter your token at the private prompt (also in [`examples/vscode-mcp.json`](./examples/vscode-mcp.json)):

```json
{
  "servers": {
    "swipeharbor": {
      "type": "http",
      "url": "https://swipeharbor.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:swipeharbor-token}"
      }
    }
  },
  "inputs": [
    {
      "id": "swipeharbor-token",
      "type": "promptString",
      "description": "SwipeHarbor MCP account token",
      "password": true
    }
  ]
}
```

### Unauthenticated Discovery Smoke Test

`initialize`, `ping`, `tools/list`, `prompts/list`, and `resources/list` require no credentials:

```sh
curl -sS -X POST https://swipeharbor.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Tools (`13` Exact Live Tools)

Verified against live `POST https://swipeharbor.com/mcp` (`tools/list`, server `1.4.0`): **10 read-only** tools and **3 account-scoped workspace write** tools. Every tool sets `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`.

| # | Tool | Access | `platform` Enum | Purpose |
|---:|---|---|---|---|
| 1 | `search_ads` | Read-only | `all` + 11 live slugs* | Search observed ads by keyword, `platform`, `format`, `category`, `subcategory`, `days`, `sort` (`newest`, `longest_running`, `most_seen`), `minDays`, `minSightings`, `searchIn` (`all`, `transcript`, `landing`, `destination`), `domain`, `sameMediaAs`, `dedupeHeadlines`, or `includeScriptHooks`. |
| 2 | `get_ad_evidence` | Read-only | 11 live slugs* | Read full 1-shot dossier for one ad (`platform` + `id` or `libraryUrl`): text, OCR, advertiser, category provenance, observational cadence, deterministic creative signals, YouTube video & Transparency links, landing preview, and auto-included Rumble spoken transcript & 0–10s/closing hooks. |
| 3 | `get_funnel` | Read-only | 11 live slugs* | Read the recorded destination path and landing page teardown for one ad: landing title/description/screenshot, full HTTP redirect hop chain, and `funnel_analysis`. Unresolved or unvisited steps remain explicit; does not navigate or recover hidden pages. |
| 4 | `compare_ads` | Read-only | *(via `ads` items)* | Compare 2–4 distinct ads side by side with a synthesized comparison matrix and optional Rumble spoken transcripts (`includeTranscripts`). Does not infer spend or performance. |
| 5 | `research_groups` | Read-only | 11 live slugs* | Aggregate advertisers (`kind=advertiser`) or destination domains (`kind=destination`) on one platform, or list ads inside a chosen group (`group`). |
| 6 | `save_ad` | Workspace write | 11 live slugs* | Swipe one ad to your saved library in a single call, optionally finding or creating a named collection (`collectionName`) or passing `collectionId` and `note`. |
| 7 | `list_saved_ads` | Read-only | `all` + 11 live slugs* | List your saved ads (newest first, 12 per page) and collections with per-collection `ad_count`. |
| 8 | `remove_saved_ad` | Workspace write | 11 live slugs* | Remove an ad from one owned collection (`collectionId`) or from your saved ads. |
| 9 | `list_watchlists` | Read-only | — | List your saved competitor/keyword watchlists with unread alert counts; set `includeAlerts=true` to inspect alert matches. |
| 10 | `manage_watchlist` | Workspace write | 11 live slugs* | Create (`action=create`) or delete (`action=delete`) a watchlist, or mark alerts read/unread (`action=mark_alert_read`). |
| 11 | `get_brand_dossier` | Read-only | — | Read a cross-network brand & funnel entity dossier by advertiser `slug` or landing `domain`: network distribution, inferred funnel stack, redirect chain graph, format velocity, longevity score, agency prospecting flags, and Mirvio handoff links. Fails closed when rollup data is unavailable. |
| 12 | `find_scaling_prospects` | Read-only | — | Rank active advertisers with agency and pay-per-call prospecting opportunities scored from observed channel mix and creative formats (`minAds`, `network`, `flag`, `limit`). |
| 13 | `build_mirvio_handoff_brief` | Read-only | 11 live slugs* | Generate sanitized 1-click SwipeHarbor-to-Mirvio Studio production handoff links (VSL Breakdown, Script Diff, Video Masher) plus a structured creative brief from an indexed ad or explicit copy inputs. |

*\*The 11 live `platform` enum slugs are: `newsbreak`, `rumble`, `youtube`, `smartnews`, `taboola`, `mgid`, `revcontent`, `outbrain`, `dianomi`, `msn_native`, `yahoo_native`.*

---

## Built-in Prompts (`6`)

Discoverable via `prompts/list`:

- `write_headlines` — Research high-frequency headlines in a niche via SwipeHarbor and draft original native ad headline variations.
- `write_video_script` — Inspect spoken Rumble video ad hooks and closing CTAs to draft original 30–45s video scripts.
- `advertorial_blueprint` — Analyze observed ad-to-landing funnels and page previews to outline an original advertorial structure.
- `competitor_teardown` — Compare an advertiser or domain across platforms, hooks, transcripts, and destination funnels.
- `daily_watchlist_briefing` — Review saved watchlists and unread alerts to brief newly observed competitor creatives.
- `landing_page_teardown` — Dissect redirect hops, landing page metadata, and ad-to-page message match from a SwipeHarbor URL or query.

## Built-in Resources (`3`)

Discoverable via `resources/list`:

- `swipeharbor://taxonomy/platforms` (`application/json`) — Supported ad networks and exact capability flags.
- `swipeharbor://taxonomy/categories` (`application/json`) — Exact category slugs, subcategories, featured niches, and offer filters for `search_ads`.
- `swipeharbor://guide/workflows` (`text/markdown`) — 1-shot tool recipes for ad teardowns, landing page audits, headline banks, Rumble hooks, duplicate hunts, and swipe-to-board.

---

## Access, Pricing & Limits

- **Discovery:** Unauthenticated `initialize`, `ping`, `tools/list`, `prompts/list`, and `resources/list` (30 requests/minute per IP).
- **Tool Calls & Quota:** Require an active SwipeHarbor Pro membership (including active `$7` 3-day Pro trial via Whop). Pro includes **2,000 tool calls per month** shared with the 7-endpoint REST API v1 — no extra fee for MCP or REST API.
- **Plans ([`swipeharbor.com/plans`](https://swipeharbor.com/plans)):**
  - **Pro:** `$79.99/month` or `$799.90/year` (`$66.66/month`; `$7` 3-day trial on Monthly Pro via Whop)
  - **All-Access Bundle:** `$149/month` (SwipeHarbor Pro + [Mirvio Studio](https://mirvio.ai) — 21 combined Hosted MCP tools across [`Media-Atlas-Team/swipeharbor-mcp`](https://github.com/Media-Atlas-Team/swipeharbor-mcp) and [`Media-Atlas-Team/mirvio-mcp`](https://github.com/Media-Atlas-Team/mirvio-mcp))
  - **Agency:** `$299/month` for 5 seats
  - **Affiliate Program:** 35% lifetime recurring commission via Whop at [`swipeharbor.com/partners`](https://swipeharbor.com/partners)
- **Discovery Metadata Endpoints:**
  - [`https://swipeharbor.com/server.json`](https://swipeharbor.com/server.json)
  - [`https://swipeharbor.com/.well-known/mcp.json`](https://swipeharbor.com/.well-known/mcp.json)
  - [`https://swipeharbor.com/.well-known/oauth-protected-resource`](https://swipeharbor.com/.well-known/oauth-protected-resource)
  - [`https://swipeharbor.com/.well-known/oauth-authorization-server/api/auth`](https://swipeharbor.com/.well-known/oauth-authorization-server/api/auth)
  - [`https://swipeharbor.com/.well-known/glama.json`](https://swipeharbor.com/.well-known/glama.json)

## Privacy, Support & License

Read the [privacy policy](https://swipeharbor.com/privacy) and [terms](https://swipeharbor.com/terms). Contact `partners@swipeharbor.com` or `support@swipeharbor.com` (`contact@mediaatl.as`). Never put credentials, tokens, account notes, or customer data in a public issue.

The MIT license covers these repository files. It does not grant free access to the hosted service or rights to third-party ad content.
