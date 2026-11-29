# SwipeHarbor MCP (`v1.1.0`)

Search **NewsBreak**, **Rumble** (including timed spoken video transcripts), and **YouTube** ads from your AI assistant across **15 MCP tools** and **5 built-in workflow prompts**. Read ad text, observation dates, headline swipe banks, spoken script hooks, and recorded landing page paths; compare creatives; manage watchlists; and organize saved collections in your SwipeHarbor account.

This repository contains public documentation and connection manifests for the hosted service. It contains no server implementation or self-hosted package.

- Server URL: `https://swipeharbor.com/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.0 (`swipeharbor:mcp`, `offline_access`) or Bearer account token
- [Setup and membership](https://swipeharbor.com/mcp)
- [Account connections](https://swipeharbor.com/account#mcp)

## Coverage and price

Search covers **NewsBreak**, **Rumble**, and **YouTube** ads. Timed spoken video transcripts (`get_transcript` and `get_script_hooks`) cover **Rumble video ads only**. Other ad networks are not searchable through this server yet.

Pro includes MCP access: **$66.58/mo billed $799/yr**, or **$79.99/mo**. The annual plan saves **$160.88** compared with twelve monthly payments. There is **no free trial**. Tool calls require a verified account and an eligible active paid membership. Your AI assistant may charge separate fees.

Observation dates, sightings, and run-day spans show when SwipeHarbor saw an ad. They do not prove continuous delivery, spend, conversions, ROAS, or profit. Tools read stored evidence only—they never start a crawl, visit an advertiser site, or transcribe on request. SwipeHarbor makes no AI model call for these tools. There is no separate REST API.

## Connect

### Claude, ChatGPT, Grok, and Gemini (OAuth 2.0)

Add a remote custom MCP connector named `SwipeHarbor` with URL `https://swipeharbor.com/mcp` and sign in through the SwipeHarbor OAuth consent screen.

- [Claude guide](examples/claude-desktop-or-connector.md)
- [ChatGPT guide](examples/chatgpt-connector.md)

### Cursor

Create an account token under [MCP connections](https://swipeharbor.com/account#mcp). Keep the value in the `SWIPEHARBOR_MCP_TOKEN` environment variable available to Cursor, then restart Cursor.

Copy [cursor-mcp.json](examples/cursor-mcp.json) into `.cursor/mcp.json` (or merge its server into your existing file) and enable SwipeHarbor in Cursor's MCP settings.

### VS Code

Create an account token under [MCP connections](https://swipeharbor.com/account#mcp). Copy [vscode-mcp.json](examples/vscode-mcp.json) into `.vscode/mcp.json`, select **Start** above the server, and enter the token in the private input prompt.

### Other Streamable HTTP clients

Set the server URL to `https://swipeharbor.com/mcp`. Use OAuth discovery if supported, or send an account token via `Authorization: Bearer <token>`. The same URL serves the setup page on `GET` and MCP JSON-RPC on `POST`.

## Tools (15)

The 15 tools below match the live `tools/list` response on `https://swipeharbor.com/mcp` (11 read-only research tools and 4 account-scoped workspace write tools):

| Tool | Access | Purpose |
|---|---|---|
| `search_ads` | Read-only | Search NewsBreak, Rumble, and YouTube ads by keyword, platform, format, sort (`newest`, `longest_running`, `most_seen`), `minDays`, `minSightings`, category, or Rumble spoken transcript (up to 12 ads/page). |
| `get_ad_evidence` | Read-only | Read one NewsBreak, Rumble, or YouTube ad: text, advertiser, category provenance, sightings, observation dates, previews, and device context. |
| `get_funnel` | Read-only | Read the recorded destination path for an ad, keeping declared links separate from observed landing pages and explicit unavailable steps. |
| `compare_ads` | Read-only | Compare recorded evidence for 2–4 distinct ads side by side, optionally including Rumble spoken transcripts and hook slices (`includeTranscripts=true`). |
| `research_groups` | Read-only | Group NewsBreak, Rumble, or YouTube ads by advertiser (`kind=advertiser`) or landing domain (`kind=destination`) and inspect ads inside a chosen group. |
| `get_transcript` | Read-only | Rumble only. Read stored timed transcripts (100 segments/page) with optional `sliceScriptHooks=true` for 0–10s opening hooks and closing 10s. |
| `get_headline_bank` | Read-only | Return up to 24 deduplicated ad headlines, body snippets, CTAs, destination domains, sightings, run days, and previews across NewsBreak, Rumble, or YouTube. |
| `get_script_hooks` | Read-only | Rumble only. Search Rumble video ads and return up to 10 ready spoken transcripts pre-sliced into `opening_hook_0_10s`, `closing_10s`, and `full_script`. |
| `list_categories` | Read-only | Return valid category slugs, featured niches, offer filters, and subcategories for exact filtering. |
| `list_saved_ads` | Read-only | List your own saved ads (12/page) and collections, optionally filtered by `collectionId`. |
| `list_watchlists` | Read-only | List your saved competitor or keyword watchlists with unread alert counts and optional alert matches (`includeAlerts=true`). |
| `save_ad` | Workspace write | Save one library ad to your saved ads and optionally add it to an owned collection with a note. |
| `create_collection` | Workspace write | Create a named collection folder in your SwipeHarbor library. |
| `remove_saved_ad` | Workspace write | Remove an ad from an owned collection or from your saved ads. |
| `manage_watchlist` | Workspace write | Create or delete a NewsBreak, Rumble, or YouTube watchlist, or mark a watchlist alert read/unread. |

## Built-in prompts (5)

Discoverable via `prompts/list`:

- `write_headlines` — Draft original native headlines grounded in `get_headline_bank`.
- `write_video_script` — Draft an original 30–45s video script grounded in `get_script_hooks`.
- `advertorial_blueprint` — Map an original advertorial layout from `search_ads` and `get_funnel`.
- `competitor_teardown` — Group and compare an advertiser or domain with `research_groups` and `compare_ads`.
- `daily_watchlist_briefing` — Summarize unread alerts across your watchlists with `list_watchlists`.

## Example prompts

- "Pull a deduplicated headline bank of 20 NewsBreak home-design headlines sorted by sightings, with CTAs and destination domains."
- "Search Rumble video transcripts for 'joint pain', return 5 pre-sliced 0–10s opening hooks and closing CTAs, and cite timestamps."
- "Find the longest-running YouTube video ads in this niche, compare three side by side, and cite the SwipeHarbor library links."
- "Show the recorded landing page path for this ad. Keep declared links separate from observed pages."
- "Create a collection called 'Q4 Hooks' and save this ad to it."

## Access and limits

Unauthenticated `initialize`, `ping`, `tools/list`, and `prompts/list` support discovery. Tool calls require an active SwipeHarbor Pro membership. OAuth uses `openid`, `email`, `offline_access`, and `swipeharbor:mcp`.

- [Protected resource metadata](https://swipeharbor.com/.well-known/oauth-protected-resource)
- [Authorization server metadata](https://swipeharbor.com/.well-known/oauth-authorization-server/api/auth)

Pro includes **2,000 tool calls per month** (setup and discovery requests do not count). Account tokens expire after 30 days without use; you can keep up to five active tokens and revoke any connection at `/account#mcp` or `/oauth/connections`. HTTP 429 returns the reset timing when a limit is reached.

## Privacy, support and license

Read the [privacy policy](https://swipeharbor.com/privacy) and [terms](https://swipeharbor.com/terms). Never put credentials, account notes, or customer data in a public issue.

The [Glama connector page](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor) provides a public directory reference.

The MIT license covers these repository files. It does not grant free access to the hosted service or rights to third-party ad content.
