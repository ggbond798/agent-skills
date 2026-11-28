---
name: x-post-reader
description: Read a specific X (Twitter) post — including long-form Articles — through the public FxTwitter API, without an X account or API key. Use when the user shares an x.com or twitter.com post link and wants its content read, translated, or summarized.
---

# X Post Reader

Read individual X posts via the FxTwitter API, which mirrors a post's public content as JSON.

## Steps

1. Extract the post ID from the link: `https://x.com/<user>/status/<id>` — the numeric `<id>` is what you need.
2. Fetch `https://api.fxtwitter.com/status/<id>` (a plain HTTPS GET; no account, no key).
3. From the JSON, use the `tweet` object: `text` for the post body, `author` for the poster, `media` for images/video, and `article.content` for long-form Articles.
4. Report the content faithfully; translate only if the user asks.

## Limits

- Reads single public posts only: no search, no timelines, no likes or replies posting.
- Private or deleted posts return nothing — say so plainly instead of guessing.
