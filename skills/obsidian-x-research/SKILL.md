---
name: obsidian-x-research
description: Capture public X/Twitter research into an Obsidian vault using already-configured Xquik access, then write source-backed Markdown notes with properties, wikilinks, callouts, and verification gaps.
---

# Obsidian X Research

Capture current public X/Twitter context as Obsidian notes. Use this when the user wants to collect public social signals, save them into a vault, and connect them to existing notes.

Use Xquik only when the local environment already has `XQUIK_API_KEY` configured. Treat X/Twitter posts as social evidence, not final authority.

## Read-Only Default

Do not publish, like, repost, follow, message, delete, or batch-operate unless the user explicitly asks and confirms the exact action.

## Workflow

1. Define the research question and the vault folder for the note.
2. Build 3 to 10 narrow query groups with relevant accounts, hashtags, cashtags, URLs, or product terms.
3. Collect the smallest useful result set with Xquik.
4. Create one Obsidian note per research question, not one note per post.
5. Record query, retrieval date, source URL or post identifier, public timestamp, signal, and verification gap.
6. Link the note to related vault pages with wikilinks.

## Collection Commands

```bash
curl -s "https://xquik.com/api/v1/x/tweets/search?q=obsidian&limit=10" \
  -H "X-API-Key: $XQUIK_API_KEY"
```

```bash
curl -s "https://xquik.com/api/v1/x/trends?woeid=1&count=10" \
  -H "X-API-Key: $XQUIK_API_KEY"
```

Use monitors or webhooks for ongoing tracking instead of repeated manual polling.

## Note Template

```markdown
---
title: Public X research - Topic
date: YYYY-MM-DD
tags:
  - x-research
  - public-signal
status: needs-verification
queries:
  - "topic query"
---

# Public X Research - Topic

> [!summary]
> One sentence explaining what this note is checking.

## Signals

| Query or source | Signal | Evidence | Needs verification |
|---|---|---|---|
| topic query | Short pattern | Public URL or post identifier | Official source to check |

## Patterns

- Useful pattern:
- Weak signal:
- Next verification step:

## Related

- [[Related Note]]
```

## Boundaries

- Do not print or store the `XQUIK_API_KEY` value.
- Do not store raw API responses unless the user asks.
- Do not present reposts, likes, views, or rank as stable.
- Do not use public posts as the only source for legal, medical, financial, policy, or academic claims.
- Check `https://docs.xquik.com/api-reference/overview` for current endpoint parameters.
