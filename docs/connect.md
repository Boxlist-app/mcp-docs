# Connect your AI assistant to Boxlist

Boxlist works with any assistant that can use a remote MCP server (Streamable HTTP). Start with the general steps
below, then use the short section for your assistant.

## How connecting works

1. **Add Boxlist to your assistant using this address.**
   - Your own Taste Fingerprint™: `https://mcp.boxlist.com/personal/mcp` (sign-in required).
   - Anonymous, with no account: `https://mcp.boxlist.com/mcp`.
2. **You're sent to Boxlist to approve.** With the personal address, your assistant opens boxlist.com. Sign in and
   approve read-only access to your saved Taste Fingerprint™. The anonymous address skips this step.
3. **Ask things like:**
   - "What's my Taste Fingerprint™? Describe it in plain words."
   - "Pick three films for tonight that match my taste and that I haven't seen."
   - "Something like Severance, but lighter. What should I watch next?"
4. **Remove access any time** in Boxlist account settings → AI assistants with access. You can also remove the
   connector in your assistant.

Signed-in users can also start this from Boxlist itself: **Connect your AI assistant** in account
settings or on [boxlist.com/ai-assistants](https://www.boxlist.com/ai-assistants). Pick your assistant there:

- **Claude** and **Cursor** connect in one tap.
- **ChatGPT**, **Meta Muse** and **Other assistants** show the address with a Copy address button and the short steps
  below.

Boxlist confirms "Connected to …" as soon as you approve. On a computer, a QR code lets you finish on your phone.

Access is read-only. Boxlist tools never change your account, lists or ratings.

## Claude

1. Select **Connect Claude** in Boxlist, or open the [prefilled install link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Boxlist&connectorUrl=https%3A%2F%2Fmcp.boxlist.com%2Fpersonal%2Fmcp)
   (sign in to Claude first if asked), or go to **Customize → Connectors → Add → Add custom connector** and paste
   the address.
2. Choose **Add**, then **Connect**.
3. You'll be sent back to Boxlist to approve access.

On Team and Enterprise plans, an owner may need to add the connector first in **Admin settings → Connectors**.
Sources: [Claude: directory vs custom connectors](https://claude.com/docs/connectors/building/directory-vs-custom),
[Claude Help Center: custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## ChatGPT

Custom MCP servers are available on ChatGPT Business, Enterprise and Edu, on the web. Once the Boxlist app is listed
in ChatGPT, you'll be able to add it from the listing instead.

1. On [chatgpt.com](https://chatgpt.com), open **Plugins**, choose **+**, then **Add custom MCP server**.
2. Name: `Boxlist`. URL: the address above. Authentication: OAuth. Tick **I understand and want to continue**, then
   **Create**.
3. You'll be sent back to Boxlist to approve access.

Afterwards, type **@** in a new chat and pick Boxlist.

Source: [OpenAI Help: connecting custom MCP servers](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

## Meta Muse

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `Boxlist`. URL: the address above. Transport: remote (Streamable HTTP).
3. Save, then choose **Connect** when Muse asks. You'll be sent back to Boxlist to approve access.

More detail, including adding it by chat message: [muse.md](muse.md).

## Cursor

1. Select **Connect Cursor** in Boxlist, or open the install link (Cursor must be installed):
   `cursor://anysphere.cursor-deeplink/mcp/install?name=boxlist&config=eyJ1cmwiOiJodHRwczovL21jcC5ib3hsaXN0LmNvbS9wZXJzb25hbC9tY3AifQ%3D%3D`
   Or add it to `~/.cursor/mcp.json`:
   ```json
   { "mcpServers": { "boxlist": { "url": "https://mcp.boxlist.com/personal/mcp" } } }
   ```
2. In **Settings → MCP**, choose **Connect** next to Boxlist.
3. You'll be sent back to Boxlist to approve access.

Sources: [Cursor install links](https://cursor.com/docs/mcp/install-links), [Cursor MCP](https://cursor.com/docs/mcp).

## Other assistants

1. Find where your assistant adds a remote MCP server or custom connector. It may be called connectors, tools,
   integrations or plugins.
2. Paste the address. If it asks about authentication, choose OAuth.
3. You'll be sent back to Boxlist to approve access.

## Troubleshooting

- "Can't reach the server": use the address exactly as shown (HTTPS, nothing added to the end).
- "Rate limit": wait a minute and try again.
- Sign-in fails with the personal address: use the anonymous address for now and try again later.
