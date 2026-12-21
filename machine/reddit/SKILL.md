---
name: reddit
description: "Browse Reddit or act on it as Jess through the signed-in Chrome session: inbox, mentions, searches, threads, and requested posts or comments."
---

# Reddit

Use the `chrome` MCP tools, which are signed in as Jess. Use old.reddit.com; it
reads cleanly and redirects to a login page when signed out. If that happens, ask
Jess to sign in.

- Inbox, unread, mentions: `https://old.reddit.com/message/{inbox|unread|mentions}`
- Listing: `https://old.reddit.com/r/{sub}/{hot|new|rising|top}` (drop `/r/{sub}` for the front page)
- Search: `https://old.reddit.com/r/{sub}/search?q={query}&restrict_sr=on`, or `/search?q={query}` for all of Reddit
- Thread: `https://old.reddit.com/r/{sub}/comments/{id}/`

"Check reddit" is read-only: report the titles, authors, asks, and permalinks that
matter. Post, comment, vote, or message only when Jess asked for it, and report the
permalink or the on-page error afterwards.

Don't create Reddit apps or accounts, use oauth.reddit.com, or copy her cookies
into another client.
