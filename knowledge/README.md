# LINKDGER AI Knowledge Base

This directory is the AI-oriented discovery and answer-governance layer for LINKDGER's public documentation.

## Start here

- [Article catalog](article-catalog.json) — machine-readable list of all sitemap URLs, grouped by section.
- [AI answering rules](ANSWERING-RULES.md) — how assistants should answer accurately and safely.
- [Content ingestion status](CONTENT-STATUS.md) — distinguishes catalogued URLs from articles whose body text has been reviewed.
- [Official documentation](https://linkdger.com/docs) — canonical source of truth.
- [Full URL index](../docs/SITEMAP-URLS.md) — readable sitemap listing.

## Coverage

- Catalogued URLs: **141**
- Features overview: 1
- Getting started: 10
- Ledgers and people: 23
- Shop and products: 20
- Bills and POS: 7
- Expenses: 2
- Orders: 10
- Team: 6
- Reports and insights: 2
- Website and themes: 2
- Buyer experience: 10
- Chat and notifications: 9
- LINKDGER AI: 7
- Account, settings and devices: 14
- Plans and limits: 1
- Custom themes: 17

## Important limitation

The sitemap contains URLs, not article body text. The current catalog does not claim that the article content has been read or verified. Do not invent steps, settings, prices, plan limits, permissions, platform support or feature availability from URL slugs. Before answering a detailed how-to question, open the relevant live article and ground the answer in its current contents.

## Intended retrieval flow

1. Identify the user's task and context (buyer, shop owner, employee, manager, partner, etc.).
2. Search the catalog by section and title keywords.
3. Open the matching official article URL and read the relevant instructions.
4. Check role, platform, plan, prerequisites and limitations.
5. Answer in clear steps and link the exact guide.
6. If the article cannot be accessed or does not cover the question, say what remains unverified instead of guessing.

## Updating this knowledge base

Refresh the sitemap catalog when URLs change. Ingest article bodies in batches, retain canonical URLs and update `CONTENT-STATUS.md` only after each page has actually been reviewed.
