# Boxlist for AI assistants (MCP)

<img src="assets/icon-512.png" alt="Boxlist" width="96" align="right">

Boxlist is a hosted [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server that lets AI assistants
use [Boxlist](https://www.boxlist.com)'s taste data: how a film, TV series, book or video game *feels*, what feels
similar across formats, a quick Taste Fingerprint™ reading from a few loved titles, and picks two people will both
enjoy. With your permission it can also read your own saved Taste Fingerprint™ and recommend for you.

**This repository is documentation only.** Boxlist runs the server; there is nothing to install or self-host. Add the
address below to any assistant that supports remote MCP servers (Claude, ChatGPT, Cursor, Meta Muse and others).

| | Address | Sign-in |
|---|---|---|
| **Anonymous** | `https://mcp.boxlist.com/mcp` | None |
| **Personal** (your own Taste Fingerprint™) | `https://mcp.boxlist.com/personal/mcp` | OAuth, read-only scope `taste:read` |

Step-by-step guides for each assistant: **[docs/connect.md](docs/connect.md)** · Meta Muse: [docs/muse.md](docs/muse.md)
· Overview for people: [boxlist.com/ai-assistants](https://www.boxlist.com/ai-assistants)

## Tools

All tools are read-only (`readOnlyHint`, `idempotentHint`). Each call returns at most **5 titles**, every one with its
boxlist.com page.

### Anonymous (`/mcp`)

| Tool | What it does |
|---|---|
| `search_titles` | Find films, TV series, books and games by name (books also by author). Returns each title's boxlist.com page and a `ref` to pass to the other tools. |
| `get_title_taste_profile` | How a title feels in plain words: its leans on Boxlist's taste dimensions (pace, tone, weight, realism and more), story themes and best-fit Taste Type, plus where to watch in the UK and US (films and TV) or platforms and stores (games). |
| `find_similar_in_feel` | Titles that feel like a given film, show, book or game, across formats: matched on taste dimensions, story themes and subjects, not just genre or cast. |
| `quick_taste_read` | Turn 2–5 titles someone loves (any mix of formats) into a short Taste Fingerprint™ reading with suggestions. |
| `match_for_two` | Titles two people will both enjoy, from one to five titles each of them loves. |

### Personal endpoint

The personal address serves the five tools above plus tools that read the signed-in user's own saved Taste
Fingerprint™. It is read-only and opt-in, and the user can revoke access at any time in Boxlist account settings →
AI assistants with access.

| Tool | What it does |
|---|---|
| `get_my_taste_fingerprint` | The user's saved Taste Type, dimension leans, loved and avoided themes and genres, and favourites. |
| `my_picks` | Their best matches now, skipping titles they've already rated. |
| `recommend_for_me` | "Something like X", a mood (lighter, faster, darker…) and/or filters: a theme or subject, an actor, a director/author/game studio, a streaming service (UK or US), a decade or years. Ranked for them; fewer results rather than padded, with an honest note. |
| `list_my_groups` | The user's Boxlist groups (Together), for picking with friends, family or a partner. |
| `what_should_we_watch` | Picks for the user and the people in one of their groups. Other members appear only by first name. |

**Authorization** follows the MCP authorization spec (OAuth 2.1): the authorization server is `https://www.boxlist.com`
(metadata at `/.well-known/oauth-authorization-server`), with authorization code + PKCE (S256), public clients,
Dynamic Client Registration, and audience-bound tokens. An unauthenticated request to the personal address answers
`401` with a `WWW-Authenticate` header pointing to the protected-resource metadata.

## Reply format

Each tool returns a readable text block and `structuredContent` matching its `outputSchema`. Every successful reply
also includes:

- `structuredContent.attribution`: `{ "text": "Data from Boxlist", "url", "terms" }`
- `structuredContent.nextStep`: one `{ "label", "url" }` link to continue on boxlist.com, for example "See more like
  Arrival on Boxlist" or "Take the 2-minute test on Boxlist for your full Taste Fingerprint™".

Links to boxlist.com carry `utm_source=mcp&utm_medium=agent&utm_campaign=<tool name>`.

## Example prompts

- "Use Boxlist to find films that feel like Arrival."
- "I love Succession, Severance and The Bear. What should I watch next?"
- "My partner loves Gilmore Girls and I love Breaking Bad. What can we both watch?"
- With the personal address: "What's my Taste Fingerprint™?" · "Something like Severance but lighter, on Netflix UK."

## Using Boxlist data (terms)

By calling the server you agree to the [terms of use](TERMS.md). In short:

1. **Credit Boxlist:** show "Data from Boxlist" with a link to https://www.boxlist.com, and keep the boxlist.com link
   given for each title.
2. **No bulk copying:** use results to answer your users' questions; don't harvest, mirror or build a dataset.
3. **No resale** of Boxlist data or the service.
4. **Fair use:** at most 5 results per call; requests are rate-limited.

The server needs no account for the anonymous address and stores nothing you send it, apart from anonymous usage
logs (which tool was called and whether it worked; see the [terms](TERMS.md)).
Privacy policy: https://www.boxlist.com/privacy. For wider or commercial use: https://www.boxlist.com/business.

## Registry and listings

- Official MCP Registry: `com.boxlist.mcp/boxlist` (see [server.json](server.json)).
- Version, title, icon and endpoints in `server.json` are maintained by Boxlist and kept in step with the live server.

## Licence and trademarks

The documentation text in this repository is licensed under [CC BY 4.0](LICENSE.md); the logo is not (all rights
reserved). No software licence is granted: the server's source code is not published. Boxlist is operated by
Watchclever Ltd. "Boxlist" and "Taste Fingerprint" are trademarks of Watchclever Ltd; you may say your product works
with Boxlist, but please don't use the names in a way that suggests Boxlist endorses it.

Questions: team@boxlist.com · More about connecting: https://www.boxlist.com/ai-assistants
