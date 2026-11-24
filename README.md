# SwipeHarbor MCP

[![SwipeHarbor MCP connector](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor/badges/score.svg)](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor)

Search NewsBreak, Rumble and YouTube ads from your AI assistant. Read ad text, dates and recorded landing page paths. Compare ads and save examples to your account.

This repository contains public documentation and connection manifests for the hosted service. It contains no server implementation or self-hosted package.

- Server URL: `https://swipeharbor.com/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.0 or an account token
- [Setup and membership](https://swipeharbor.com/mcp)
- [Account connections](https://swipeharbor.com/account#mcp)

## Coverage and price

Search covers NewsBreak, Rumble and YouTube. Timed transcripts cover Rumble video ads only. Meta, TikTok, Taboola and SmartNews are coming soon. You cannot search those four networks yet.

Pro includes MCP access: **$66.58/mo billed $799/yr**, or **$79.99/mo**. The annual plan saves **$160.88** against twelve monthly payments. There is **no free trial**. You need a verified account and an eligible active paid membership. Your assistant may charge separate fees.

Dates show when SwipeHarbor saw an ad. They do not prove continuous delivery, spend, conversions or profit. The tools use stored evidence. They do not collect new ads or generate media. SwipeHarbor makes no AI model call for these tools. There is no separate REST API.

## Connect

### Claude and Claude Desktop

Add a remote custom connector named `SwipeHarbor` with URL `https://swipeharbor.com/mcp`. Connect through the SwipeHarbor OAuth sign-in page. See [the Claude guide](examples/claude-desktop-or-connector.md).

### Cursor

Create an account token under [MCP connections](https://swipeharbor.com/account#mcp). Keep the value in the `SWIPEHARBOR_MCP_TOKEN` environment variable available to Cursor. Restart Cursor after you set it.

Copy [cursor-mcp.json](examples/cursor-mcp.json) into `.cursor/mcp.json`, or merge its server into your existing file. Enable SwipeHarbor in Cursor's MCP settings. The example stores a variable reference, not a token. [Cursor configuration reference](https://cursor.com/docs/mcp).

### VS Code

Create an account token under [MCP connections](https://swipeharbor.com/account#mcp). Copy [vscode-mcp.json](examples/vscode-mcp.json) into `.vscode/mcp.json`, or merge its server and input into your existing file. Select Start above the server. Enter the token in the private input prompt. Approve the server trust prompt if you trust this connection.

### ChatGPT

Create a custom MCP connection with OAuth and URL `https://swipeharbor.com/mcp`. Your plan and workspace controls determine access. Select SwipeHarbor for the chat. See [the ChatGPT guide](examples/chatgpt-connector.md).

### Other Streamable HTTP clients

Set the server URL to `https://swipeharbor.com/mcp`. Use OAuth discovery if your client supports it. Otherwise, use an account token through the `Authorization` header with the `Bearer` scheme. Keep credentials in your client's private credential store.

The same URL serves the setup page through GET and MCP through POST. Use an MCP client, not an HTML page reader, for tool calls.

## Tools

The titles below match the live `tools/list` response checked on November 23, 2026.

| Tool | Title | Purpose |
|---|---|---|
| `search_ads` | Search ads | Search by keyword, platform, format and date. Returns up to 12 ads per page. |
| `get_ad_evidence` | Get ad details | Read one ad's text, category, dates and device context. |
| `get_funnel` | Get landing page path | Read the recorded destination path. Unvisited or failed steps remain explicit. |
| `compare_ads` | Compare ads | Compare the stored evidence for two to four distinct ads. |
| `research_groups` | Research advertisers and landing domains | Group ads by advertiser or destination domain on one supported platform. |
| `get_transcript` | Get Rumble video ad transcript | Read a stored timed Rumble transcript. This does not create a transcript. |
| `list_saved_ads` | List saved ads | Read your saved ads and collections. |
| `save_ad` | Save an ad | Save an ad to your account or an owned collection. An optional note replaces the prior note. |

Seven tools only read data. `save_ad` writes to your account. Ask explicitly before you use it. Use the ad IDs and platforms returned by search. Do not invent IDs. Follow the returned pagination fields for more results.

## Example prompts

- “Find recent NewsBreak ads for dog products and show me the hooks.”
- “Which NewsBreak home internet ads stayed in the library the longest?”
- “Compare these two sports app ads. What does each one lead with?”
- “Open this travel ad and tell me the headline, the text under it and when it ran.”
- “Show the recorded landing page path for this ad. Keep unknown steps explicit.”
- “Read the stored transcript for this Rumble video ad, if available.”
- “Save this ad to my saved ads.”

These prompts do not promise a particular result. The current library and your account access determine the response.

## Access and limits

Unauthenticated `initialize` and `tools/list` support discovery. Tool calls require paid MCP access. OAuth uses the `swipeharbor:mcp` scope; `offline_access` supports continued access through refresh tokens.

- [Protected resource metadata](https://swipeharbor.com/.well-known/oauth-protected-resource)
- [Authorization server metadata](https://swipeharbor.com/.well-known/oauth-authorization-server/api/auth)

The account allowance includes 2,000 tool calls per month. Setup and discovery requests do not count. Account tokens expire after 30 days without use. You can keep up to five active tokens. Your account page shows current usage and access. HTTP 429 indicates a limit; use the response's retry details.

## Privacy, support and license

Read the [privacy policy](https://swipeharbor.com/privacy) and [terms](https://swipeharbor.com/terms). Use the support contact on the SwipeHarbor website. Never put credentials, account notes or customer data in a public issue.

The [Glama connector page](https://glama.ai/mcp/connectors/com.swipeharbor/swipeharbor) provides a public directory reference.

The MIT license covers these repository files. It does not grant free access to the hosted service or rights to third-party ad content.
