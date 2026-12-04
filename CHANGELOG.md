# Changelog

Changes to the hosted Boxlist MCP server, as they affect people using it. Server version: see `server.json`.

## 21 November 2026
- Together tools on the personal address: `list_my_groups` and `what_should_we_watch`, for picking with the people in
  your Boxlist groups.

## 16 November 2026
- Matching now uses all 15 of Boxlist's taste scales, so taste reads and picks are more precise. (Later in
  November, Taste Types moved to the site's current set of seven.)

## 14 November 2026
- `recommend_for_me` filters: theme or subject, actor, director/author/game studio, streaming service (UK/US), decade
  or years.

## 11–12 November 2026 (version 0.2.0)
- Personal address `https://mcp.boxlist.com/personal/mcp`: read-only access to your own saved Taste Fingerprint™
  (OAuth, scope `taste:read`), with `get_my_taste_fingerprint`, `my_picks` and `recommend_for_me`.
- Listed in the official MCP Registry as `com.boxlist.mcp/boxlist`.

## 9 November 2026
- First public pilot at `https://mcp.boxlist.com/mcp` (anonymous, read-only): `search_titles`,
  `get_title_taste_profile`, `find_similar_in_feel`, `quick_taste_read`, `match_for_two`.
