# SwipeHarbor MCP (`v1.4.0`)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.swipeharbor%2Fswipeharbor%20v1.4.0-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers/com.swipeharbor%2Fswipeharbor/versions)
[![SwipeHarbor MCP connector](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor/badges/score.svg)](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor)
[![Chrome Extension v1.8.0](https://img.shields.io/badge/Chrome%20Extension-v1.8.0%20Store%20%26%20Funnel%20X--Ray-16a34a)](https://chromewebstore.google.com/detail/swipeharbor-ad-pixel-funn/amhpaiflbdngkpenmdlbdchgkfkfilka)

Hosted **Streamable HTTP** MCP server (`com.swipeharbor/swipeharbor`, live server version **`1.4.0`**) operated by **Media Atlas**. Connects Claude, ChatGPT, Cursor, Windsurf, VS Code, Claude Code, Grok, and Gemini to SwipeHarbor's observed ad-intelligence library across **13 Hosted MCP tools**, **6 built-in prompts**, and **3 static taxonomy & workflow resources**.

> This repository contains public documentation and connection manifests (`server.json`, `smithery.yaml`, `glama.json`) for the hosted service. It contains no server implementation or self-hosted package.

- **Server URL:** `https://swipeharbor.com/mcp` *(Streamable HTTP — serves the HTML setup page on browser `GET` and MCP JSON-RPC on `POST`, rewritten to `/api/mcp`)*
- **Server Info (`initialize`):** `name: "swipeharbor"`, `version: "1.4.0"`
- **Authentication:** Unauthenticated discovery for `initialize`, `ping`, `tools/list`, `prompts/list`, and `resources/list`. Tool calls use OAuth 2.0 with Dynamic Client Registration (`openid`, `email`, `offline_access`, `swipeharbor:mcp`) or a personal Bearer token (`Authorization: Bearer shmcp_...`) from [`swipeharbor.com/account#mcp`](https://swipeharbor.com/account#mcp).
- **Official MCP Registry:** [`com.swipeharbor/swipeharbor` (`v1.4.0`)](https://registry.modelcontextprotocol.io/v0.1/servers/com.swipeharbor%2Fswipeharbor/versions) · Manifest: [`server.json`](./server.json) & [`swipeharbor.com/server.json`](https://swipeharbor.com/server.json)
- **Glama Connector:** [`glama.ai/mcp/connectors/com.swipeharbor/swipeharbor`](https://glama.ai/mcp/connectors/com.swipeharbor/swipehar) · **Smithery Manifest:** [`smithery.yaml`](./smithery.yaml)
- **Setup Docs & REST API:** [`swipeharbor.com/mcp`](https://swipeharbor.com/mcp) · [REST API v1 Docs (`/ad-spy-api`)](https://swipeharbor.com/ad-spy-api) · [`openapi.json`](https://swipeharbor.com/openapi.json)

---

## Live Library Scale Across 13 Live Networks & 5 Core Pillars (`2026-12-27`)

SwipeHarbor's live production index covers **`1,143,072` canonical creatives (`1.78M+` AppLovin sightings, `1.52M+` NewsBreak observations, `1.00M+` live active Meta sightings, and `759.1K+` Native catalog executions)** across **13 live ad networks** broken out across all **5 core direct-response pillars** plus Rumble spoken VSLs, with **`3,404+` published spoken video transcripts across 4 networks** (verified `2026-12-27T14:13:03Z`):

1. **NewsBreak:** `31,456` canonical creatives (`16,364` video / `15,078` image) + `649+` published spoken video transcripts at [`/newsbreak-ad-spy`](https://swipeharbor.com/newsbreak-ad-spy)
2. **AppLovin / Axon:** `53,814` live MAX SDK creatives (`1,782,944` sightings across `2,549` host apps; `19,400` Web DTC creatives across `1,548` domains; `647+` published spoken video transcripts) + `1,722` verified Axon pixel brands across `7,925` scanned domains (`21.7%` adoption) at [`/applovin-ads`](https://swipeharbor.com/applovin-ads) & free [`/tools/applovin-axon-checker`](https://swipeharbor.com/tools/applovin-axon-checker)
3. **Facebook / Meta:** `357,581` canonical deduplicated creatives (`1.00M+` live active sightings) at [`/meta-ad-spy`](https://swipeharbor.com/meta-ad-spy)
4. **Google / YouTube:** `233,230` indexed creatives (`193,310` playable videos, `98.53%` funnel coverage, `186+` published spoken video transcripts) at [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy)
5. **Native (8 Separate Live US Networks — `462,682` canonical / `759,184` catalog executions):** Taboola (`275,536` execs), MGID (`216,557`), Outbrain / Teads (`99,727`), RevContent (`64,646`), MSN Native (`43,133`), Dianomi (`37,420`), Yahoo Native (`12,726`), and SmartNews (`9,439`)
- **Spoken Video / VSL Transcripts (`3,404+` across 4 networks):** Rumble (`1,922` grouped / `17,278` ready executions from `4,309` canonical ads), NewsBreak (`649+`), AppLovin Web DTC (`647+`), and YouTube (`186+`). *(TikTok is not covered by SwipeHarbor.)*

- **Free Zero-Login Lookup Tools:** [AppLovin / Axon Pixel & Ad Checker (`/tools/applovin-axon-checker`)](https://swipeharbor.com/tools/applovin-axon-checker) · [Cross-Network Brand Ad Lookup (`/brand-ad-lookup`)](https://swipeharbor.com/brand-ad-lookup) · [2027 State of Direct-Response Ads (`/state-of-direct-response-ads-2027`)](https://swipeharbor.com/state-of-direct-response-ads-2027) · [2027 Ad Spy Comparisons (`/compare`)](https://swipeharbor.com/compare)
- **MCP `platform` Enum (Exact Live Schema — 11 Slugs):** `newsbreak`, `rumble`, `youtube`, `smartnews`, `taboola`, `mgid`, `revcontent`, `outbrain`, `dianomi`, `msn_native`, `yahoo_native` (plus `all` on `search_ads` and `list_saved_ads`). Meta and AppLovin / Axon creatives are live across SwipeHarbor's web library, public hubs ([`/meta-ad-spy`](https://swipeharbor.com/meta-ad-spy), [`/applovin-ads`](https://swipeharbor.com/applovin-ads)), and `GET https://swipeharbor.com/api/public/applovin-axon`.
- **2027 Open Benchmark Datasets (CC-BY-4.0 at [`Media-Atlas-Team/ad-intelligence-benchmarks`](https://github.com/Media-Atlas-Team/ad-intelligence-benchmarks)):**
  - [Latest 5-Pillar Live Index (`data/latest.json`)](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.json)
  - [2027 AppLovin / Axon DTC Index](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.json)
  - [2027 US Insurance Ad Index](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.json) · [Insurance Ads Hub](https://swipeharbor.com/insurance-ads)
  - [2027 Cross-Network & Vertical Distribution](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.json) · [Live Benchmarks](https://swipeharbor.com/benchmarks)
  - [2027 Multi-Network Video Transcript & VSL Index](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.json)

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

## Built-in Prompts (`6`) & Resources (`3`)

- **Prompts (`prompts/list`):** `write_headlines`, `write_video_script`, `advertorial_blueprint`, `competitor_teardown`, `daily_watchlist_briefing`, `landing_page_teardown`.
- **Resources (`resources/list`):** `swipeharbor://taxonomy/platforms` (`application/json`), `swipeharbor://taxonomy/categories` (`application/json`), `swipeharbor://guide/workflows` (`text/markdown`).

---

## Access, Pricing & `$149/mo` 21-Tool All-Access Bundle

- **Discovery:** Unauthenticated `initialize`, `ping`, `tools/list`, `prompts/list`, and `resources/list` (30 requests/minute per IP).
- **Tool Calls & Quota:** Require an active SwipeHarbor Pro membership (including active **`$7` 3-day trial, then `$79.99/mo`** via Whop). Pro includes **2,000 flat monthly MCP + REST API v1 calls** at no extra API fee.
- **Plans ([`swipeharbor.com/plans`](https://swipeharbor.com/plans)):**
  - **SwipeHarbor Pro:** **`$7` 3-day trial, then `$79.99/mo`** (or `$799.90/yr` — `$66.66/mo`)
  - **All-Access Bundle:** **`$149/mo` (`$1,490/yr`)** — pairs **SwipeHarbor Pro** (`13` Hosted MCP tools across 13 live networks) with **[Mirvio Studio](https://mirvio.ai)** (`8` Hosted MCP tools at [`Media-Atlas-Team/mirvio-mcp`](https://github.com/Media-Atlas-Team/mirvio-mcp), `5,000` monthly cloud outputs; public read-only `initialize`/`tools/list` discovery on `https://mirvio.ai/api/mcp` + revocable Bearer token for `tools/call`) for **21 combined Hosted MCP tools** under one Whop subscription.
  - **Agency:** `$299/mo` for 5 named seats
  - **Partner & Affiliate Program:** **35% lifetime recurring commission** via Whop at [`swipeharbor.com/partners`](https://swipeharbor.com/partners)
- **Discovery Metadata Endpoints:**
  - [`https://swipeharbor.com/server.json`](https://swipeharbor.com/server.json)
  - [`https://swipeharbor.com/.well-known/mcp.json`](https://swipeharbor.com/.well-known/mcp.json)
  - [`https://swipeharbor.com/.well-known/oauth-protected-resource`](https://swipeharbor.com/.well-known/oauth-protected-resource)
  - [`https://swipeharbor.com/.well-known/oauth-authorization-server/api/auth`](https://swipeharbor.com/.well-known/oauth-authorization-server/api/auth)
  - [`https://swipeharbor.com/.well-known/glama.json`](https://swipeharbor.com/.well-known/glama.json)

## Privacy, Support & License

Read the [privacy policy](https://swipeharbor.com/privacy) and [terms](https://swipeharbor.com/terms). Contact `partners@swipeharbor.com` or `support@swipeharbor.com` (`contact@mediaatl.as`). Never put credentials, tokens, account notes, or customer data in a public issue.

The MIT license covers these repository files. It does not grant access to the hosted service or rights to third-party ad content.

## Official Chrome Extension, 2027 Reports & Partner Program

- **SwipeHarbor Chrome Extension (Save Ads, Unwrap Trackers & Store X-Ray):** [Install on Chrome Web Store](https://chromewebstore.google.com/detail/swipeharbor-save-ads-and/amhpaiflbdngkpenmdlbdchgkfkfilka) · [Extension Overview](https://swipeharbor.com/extension)
- **Mirvio Downloader Chrome Extension (Save & Clean Ad Videos across TikTok, Meta, YouTube, IG):** [Install on Chrome Web Store](https://chromewebstore.google.com/detail/mirvio-downloader/dehkebdjcfhiflbbefoffldchgkfinne) · [mirvio.ai/extensions](https://mirvio.ai/extensions)
- **Latest 2027 Empirical Ad Intelligence Reports:** [AppLovin Axon DTC Ads 2027](https://swipeharbor.com/reports/applovin-axon-dtc-ads-2027) · [Window Replacement & Home Services Ads 2027](https://swipeharbor.com/reports/window-replacement-home-services-ads-2027) · [Insurance Ads Benchmark 2027](https://swipeharbor.com/reports/insurance-ads-benchmark-2027) · [Machine-Readable llms.txt](https://swipeharbor.com/llms.txt)
- **Affiliate Partner Program (35% Lifetime Recurring via Whop):** [swipeharbor.com/affiliates](https://swipeharbor.com/affiliates)

---

## Latest 2027 Vertical Reports, Mirvio Meta Bulk Uploader & Affiliate Program (`2026-12-28`)

- **2027 Window Replacement & Home Services Ad Report (`89,246+` creatives across 12 networks):** [`swipeharbor.com/reports/window-replacement-home-services-ads-2027`](https://swipeharbor.com/reports/window-replacement-home-services-ads-2027)
- **2027 GLP-1, Weight Loss & Supplements Ad Report (`24,479` creatives across 9 networks):** [`swipeharbor.com/reports/glp1-weight-loss-supplements-ads-2027`](https://swipeharbor.com/reports/glp1-weight-loss-supplements-ads-2027)
- **All-Access Bundle (`$149/mo`) + Mirvio Direct Meta Marketing API v25.0 Bulk Uploader:** [`swipeharbor.com/bundle`](https://swipeharbor.com/bundle) · [`mirvio.ai/features/meta-bulk-uploader`](https://mirvio.ai/features/meta-bulk-uploader) (replaces `$249–$599/mo` AdManage.ai + standalone ad spies in one workflow).
- **Live Creator Code & 35% Recurring Affiliates:** Use **`CREATOR20`** at Whop checkout for **20% off every recurring payment**, or earn **35% lifetime recurring commissions** at [`swipeharbor.com/affiliates`](https://swipeharbor.com/affiliates) and [`mirvio.ai/affiliates`](https://mirvio.ai/affiliates).


---

## Latest 2027 Empirical Reports & All-Access Creative Pipeline

- **2027 Cross-Platform Affiliate Funnels Benchmark (`2,207,785` Executions · `68,713` Affiliate-Hop Chains):** [`https://swipeharbor.com/reports/affiliate-funnels-2027`](https://swipeharbor.com/reports/affiliate-funnels-2027)
- **2027 YouTube Video & VSL Ads Benchmark (`235,515` Live Creatives):** [`https://swipeharbor.com/reports/youtube-ads-2027`](https://swipeharbor.com/reports/youtube-ads-2027)
- **All-Access Bundle (`$149/mo` on Whop · Code `CREATOR20` = 20% off recurring):** Pairs SwipeHarbor Pro (`13` live networks + `13` Hosted MCP tools) with **Mirvio Studio** — including the unified **All-in-One Browser CapCut Video Editor + AI Auto-Captions + Auto-Cut Silence** ([`https://mirvio.ai/features/video-editor`](https://mirvio.ai/features/video-editor)) and **Direct Meta Marketing API v25.0 Bulk Uploader** ([`https://mirvio.ai/features/meta-bulk-uploader`](https://mirvio.ai/features/meta-bulk-uploader)) for **22 combined Hosted MCP tools**.
