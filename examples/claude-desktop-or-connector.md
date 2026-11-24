# Connect Claude

You need a verified SwipeHarbor account with an eligible active paid membership. Claude plan and workspace controls can affect custom connector access.

1. Open Claude's Connectors page under Customize or Settings.
2. Select Add, then Custom, then Web, or select Add custom connector.
3. Enter `SwipeHarbor` as the name.
4. Enter `https://swipeharbor.com/mcp` as the remote URL.
5. Select OAuth with automatic client registration when available.
6. Sign in to SwipeHarbor.
7. Approve the requested access.
8. Start a chat with the connector enabled.
9. Ask: “Find recent NewsBreak ads for dog products and show me the hooks.”

Claude Desktop uses the remote connector flow. This hosted service does not need a local stdio command or a server installation.

For Claude Code, add the HTTP server:

```sh
claude mcp add --transport http swipeharbor https://swipeharbor.com/mcp
```

Open `/mcp` in Claude Code to complete sign-in.

The custom connector is separate from a published directory entry. These steps do not imply directory approval.

See [Claude's connector guide](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) for current menu labels.
