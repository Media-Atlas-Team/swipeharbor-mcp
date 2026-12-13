# SwipeHarbor MCP (`v1.3.0`)

Search **9 live ad networks** — **NewsBreak**, **Taboola**, **Outbrain**, **MGID**, **RevContent**, **SmartNews**, **Dianomi**, **YouTube**, and **Rumble** (with timed spoken video transcripts) — directly from your AI assistant across **10 MCP tools**, **6 built-in workflow prompts**, and **3 taxonomy/workflow resources**.

Read ad copy, observation dates, sightings, headline swipe banks, spoken Rumble VSL hooks, and observed redirect chains & landing pages; compare creatives side by side; track cross-channel brands; manage watchlists; and organize saved collections inside Claude, ChatGPT, Cursor, VS Code, Grok, or Gemini.

This repository contains public documentation and connection manifests for the hosted service. It contains no server implementation or self-hosted package.

- **Server URL:** `https://swipeharbor.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.0 (`swipeharbor:mcp`, `offline_access`) or Bearer account token
- **Setup & docs:** [swipeharbor.com/mcp](https://swipeharbor.com/mcp)
- **Account connections:** [swipeharbor.com/account#mcp](https://swipeharbor.com/account#mcp)
- **Free cross-channel brand lookup:** [swipeharbor.com/brand-ad-lookup](https://swipeharbor.com/brand-ad-lookup)
- **Telehealth & Online RX ad intelligence:** [swipeharbor.com/ad-spy-for-telehealth](https://swipeharbor.com/ad-spy-for-telehealth)
- **AI Ad Workflow playbooks:** [swipeharbor.com/ai-ad-workflow](https://swipeharbor.com/ai-ad-workflow)

## Coverage and pricing

- **9 live networks:** NewsBreak, Taboola, Outbrain, MGID, RevContent, SmartNews, Dianomi, YouTube, and Rumble.
- **Spoken transcripts:** Timed spoken video transcripts (`searchIn=transcript` and `includeScriptHooks=true`) cover **Rumble video ads**.
- **Funnel & redirect chains:** Native ads record observed redirect hops and captured landing pages separately from declared URLs.
- **Pricing (Whop billing):** Start with a **$0 3-day free Pro trial** at [swipeharbor.com/plans](https://swipeharbor.com/plans), then **$79.99/mo Pro** (or **$66.58/mo billed $799/yr**), **$149/mo All-Access Bundle** (SwipeHarbor Pro + Mirvio Studio), or **$299/mo 5-Seat Agency**. Hosted MCP (10 tools, 6 prompts, 3 resources) and **7 REST API v1 endpoints** are included with Pro at no extra fee.
- **Evidence boundaries:** Observation dates, sightings, and run-day spans reflect when SwipeHarbor observed an ad. They do not prove continuous delivery, spend, conversions, ROAS, or profit. Tools read stored evidence only and make no third-party AI calls on your behalf.

## Connect

### Claude, ChatGPT, Grok, and Gemini (OAuth 2.0)

Add a remote custom MCP connector named `SwipeHarbor` with URL `https://swipeharbor.com/mcp` and sign in through the SwipeHarbor OAuth consent screen.

- [Claude guide](examples/claude-desktop-or-connector.md)
- [ChatGPT guide](examples/chatgpt-connector.md)

### Cursor

Create an account token under [MCP connections](https://swipeharbor.com/account#mcp). Export it as `SWIPEHARBOR_MCP_TOKEN`, copy [cursor-mcp.json](examples/cursor-mcp.json) into `.cursor/mcp.json`, and restart Cursor.

### VS Code

Create an account token under [MCP connections](https://swipeharbor.com/account#mcp). Copy [vscode-mcp.json](examples/vscode-mcp.json) into `.vscode/mcp.json`, select **Start**, and enter the token in the private prompt.

### Other Streamable HTTP clients

Set the server URL to `https://swipeharbor.com/mcp`. Use OAuth discovery or send `Authorization: Bearer <token>`. The same URL serves the setup page on `GET` and MCP JSON-RPC on `POST`.

## Tools (10)

The 10 tools below match the live `tools/list` response on `https://swipeharbor.com/mcp` (7 read-only research tools and 3 account-scoped workspace write tools):

| Tool | Access | Purpose |
|---|---|---|
| `search_ads` | Read-only | Search all 9 live networks (`platform=all` or a single network) by keyword, format, category, sort (`newest`, `longest_running`, `most_seen`), `minDays`, `minSightings`, `dedupeHeadlines`, `includeScriptHooks`, `searchIn=transcript\|landing\|destination`, `domain`, or `sameMediaAs`. |
| `get_ad_evidence` | Read-only | Read full stored evidence for a single ad: text, advertiser, category provenance, sightings, observation dates, previews, Rumble transcript slices, and device context. |
| `get_funnel` | Read-only | Read the recorded destination path for an ad, keeping declared links separate from observed redirect hops, captured landing pages, and explicit unavailable steps. |
| `compare_ads` | Read-only | Compare recorded evidence for 2–4 distinct ads side by side, optionally including Rumble spoken transcripts and hook slices (`includeTranscripts=true`). |
| `research_groups` | Read-only | Group ads by advertiser (`kind=advertiser`) or landing domain (`kind=destination`) and inspect creatives inside a chosen brand or domain group. |
| `list_saved_ads` | Read-only | List your saved ads and collections, optionally filtered by `collectionId`. |
| `list_watchlists` | Read-only | List your saved competitor or keyword watchlists with unread alert counts and optional alert matches (`includeAlerts=true`). |
| `save_ad` | Workspace write | Save an ad to your library and optionally file it into a collection with notes. |
| `remove_saved_ad` | Workspace write | Remove an ad from a collection or from your saved ads. |
| `manage_watchlist` | Workspace write | Create or delete a competitor or keyword watchlist, or mark watchlist alerts read/unread. |

## Built-in prompts (6)

Discoverable via `prompts/list`:

- `write_headlines` — Draft original native headlines grounded in live high-frequency ad data.
- `write_video_script` — Draft an original 30–45s video script grounded in spoken Rumble VSL hooks.
- `advertorial_blueprint` — Map an original advertorial structure from observed ad-to-landing funnels.
- `competitor_teardown` — Group and compare an advertiser or landing domain across networks, hooks, and funnels.
- `daily_watchlist_briefing` — Summarize unread alerts across your saved watchlists.
- `landing_page_teardown` — Break down observed landing page positioning, bridge copy, and offer structure.

## Built-in resources (3)

Discoverable via `resources/list`:

- `swipeharbor://taxonomy/platforms` — Live network coverage and capabilities.
- `swipeharbor://taxonomy/categories` — Valid category and subcategory slugs for exact filtering.
- `swipeharbor://guide/workflows` — End-to-end research workflows for media buyers, telehealth, ecommerce, affiliate, and agency teams.

## Example prompts

- "Search all 9 networks for GLP-1 and hair-loss telehealth ads running 14+ days, group by advertiser, and show the observed landing page domains."
- "Pull a deduplicated headline bank of 20 Taboola and Outbrain joint-pain headlines sorted by sightings, with CTAs and destination domains."
- "Search Rumble video transcripts for 'neuropathy', return 5 pre-sliced 0–10s opening hooks and closing CTAs with timestamps."
- "Find the longest-running YouTube ads for an ecommerce brand, compare three side by side, and cite the SwipeHarbor library links."
- "Show the full redirect chain for this native ad. Keep declared links separate from observed landing pages."

## Access and limits

Unauthenticated `initialize`, `ping`, `tools/list`, `prompts/list`, and `resources/list` support discovery. Tool calls require an active SwipeHarbor Pro membership (including active Pro trials). OAuth uses `openid`, `email`, `offline_access`, and `swipeharbor:mcp`.

- [Protected resource metadata](https://swipeharbor.com/.well-known/oauth-protected-resource)
- [Authorization server metadata](https://swipeharbor.com/.well-known/oauth-authorization-server/api/auth)

Pro includes **2,000 tool calls per month** (setup and discovery requests do not count). Account tokens expire after 30 days without use; you can keep up to five active tokens and revoke any connection at `/account#mcp` or `/oauth/connections`. HTTP 429 returns the reset timing when a limit is reached.

## Privacy, support and license

Read the [privacy policy](https://swipeharbor.com/privacy) and [terms](https://swipeharbor.com/terms). Never put credentials, account notes, or customer data in a public issue.

The [Glama connector page](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor) provides a public directory reference.

The MIT license covers these repository files. It does not grant free access to the hosted service or rights to third-party ad content.
