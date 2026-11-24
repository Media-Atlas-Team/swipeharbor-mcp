# Connect ChatGPT

You need a verified SwipeHarbor account with an eligible active paid membership. ChatGPT plan and workspace controls determine custom MCP access.

1. Open ChatGPT Settings.
2. Open Apps or Apps and connectors.
3. Enable developer mode if your account provides this control.
4. Create a custom MCP connection named `SwipeHarbor`.
5. Enter `https://swipeharbor.com/mcp` as the MCP URL.
6. Select OAuth.
7. Use automatic client registration when available.
8. Sign in to SwipeHarbor and approve access.
9. Select SwipeHarbor in a chat.
10. Ask: “Find recent NewsBreak ads for dog products and show me the hooks.”

The server publishes OAuth discovery metadata. Its scopes include `swipeharbor:mcp` and `offline_access`. Do not paste an account token into a public configuration.

A custom connection does not mean that OpenAI has approved a directory entry. The public directory has a separate review process. Menu names can change.

See [the OpenAI connection guide](https://developers.openai.com/apps-sdk/deploy/connect-chatgpt) for current account requirements.
