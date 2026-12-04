# Connect Boxlist to Meta Muse (custom connector)

For the general steps and other assistants (Claude, ChatGPT, Cursor), see [connect.md](connect.md).

Meta Muse (US and Canada) can use any public remote MCP server as a **custom connector**, so you can add Boxlist
today.

## In the Muse app

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `Boxlist`. URL: `https://mcp.boxlist.com/mcp`. Transport: remote (Streamable HTTP). Authentication: none.
3. Save, then try: "Use Boxlist to find films that feel like Arrival", or "I love Succession, Severance and The Bear.
   What should I watch next?"

Or ask Muse in a chat:

```
Add a custom connector.
Name: Boxlist
Transport: remote streamable HTTP
URL: https://mcp.boxlist.com/mcp
Auth: none
```

Muse asks before first use of each tool (all Boxlist tools are read-only). To remove the connector, go to
**Settings → Connectors → Boxlist → Disconnect**.

## Your own Taste Fingerprint™

Add a second connector with the URL `https://mcp.boxlist.com/personal/mcp`. Muse opens Boxlist so you can sign in
and approve read-only access to your saved Taste Fingerprint™. You can revoke that access any time in Boxlist
account settings → AI assistants with access. See [the README](../README.md#personal-endpoint).

## Troubleshooting

- "Can't reach the server": the URL must be exactly `https://mcp.boxlist.com/mcp` (HTTPS, with no trailing path).
- A tool reply says "Rate limit": wait a minute and try again.
- Results: each call returns at most 5 titles, each with a boxlist.com link. Credit them as "Data from Boxlist".
