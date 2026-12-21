---
name: social-fetch
description: "Read a social post from its URL without signing in: X, LinkedIn, Instagram, TikTok, Bluesky, Reddit, Mastodon, Threads, or Hacker News. Use the reddit skill for signed-in Reddit browsing or actions."
metadata:
  version: 0.2.0
  source: coreyhaines31/makerskills
---

# Social post fetching

Return the post itself with its link, author, and date. Include replies, threads,
media, or raw data only when asked. Say what you couldn't get; never fill a gap
with an invented number.

These routes need no login. All were tested with curl on 2026-12-21 with public
posts from large accounts. Reddit refuses curl's default user agent, so pass
`-A 'Mozilla/5.0'` there. Don't send a full browser user agent: Threads and
Instagram then return a 200 page without the post.

| Platform | Route |
| --- | --- |
| X | `https://api.fxtwitter.com/{user}/status/{id}`. If `tweet.text` looks short, read `tweet.article`. Replies: `https://api.fxtwitter.com/2/conversation/{id}`. Self-threads: `https://api.fxtwitter.com/2/thread/{id}`. Backups: `https://api.vxtwitter.com/{user}/status/{id}`, `https://publish.x.com/oembed?url={url}` |
| LinkedIn | Fetch the public `/posts/` page and read its JSON-LD, or `https://www.linkedin.com/embed/feed/update/urn:li:activity:{id}` |
| Instagram | `https://www.instagram.com/p/{code}/embed/captioned/` |
| TikTok | The video page's `__UNIVERSAL_DATA_FOR_REHYDRATION__` JSON, under `webapp.video-detail`; `statusCode` 10204 means removed |
| Bluesky | `https://public.api.bsky.app/xrpc/app.bsky.feed.getPostThread?uri=at://{handle}/app.bsky.feed.post/{id}` |
| Reddit | `https://embed.reddit.com/r/{sub}/comments/{id}/` for the post. Comments need the [reddit](../reddit/SKILL.md) skill |
| Mastodon | `https://{instance}/api/v1/statuses/{id}`, and `/context` for replies |
| Threads | The page's `og:description`. A bad ID also returns 200: it redirects to a login page whose description starts with "Join Threads", or keeps the URL and has no description |
| Hacker News | `https://hn.algolia.com/api/v1/items/{id}` |

Known dead ends: Nitter instances, and Reddit's `.json` URLs. A 200 can still be a
login wall or a notice, so check that the body is the post.

When a route fails, open the post with the `chrome` MCP tools. For old or deleted
posts, try the Wayback Machine with the full URL, slug included. A paid scraping
provider is a new vendor: ask first.

Adapted from Corey Haines's Maker Skills; see
[attribution](references/attribution.md).
