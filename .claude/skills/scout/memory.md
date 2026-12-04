---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-30 | company | home, pricing, built-for, solution pages, legal center, author pages, blog, novatalent.com | curl -sL raw HTML: server-rendered, every page and the author pages with their LinkedIn links | none |
| 2026-11-30 | company | LinkedIn company record, funding press, podcasts | Exa fetch and search | the LinkedIn record counts members as employees, 3,922, against a size field of 11-50 |
| 2026-11-30 | company | help center help-recruiter.novatalent.com | curl | a menu shell with no article text; a browser was not tried |
| 2026-11-30 | competitors | rival sites, LinkedIn business pages, Nova's comparison posts | curl -sL raw HTML | none |
| 2026-11-30 | competitors | seekout.com | Firecrawl scrape, after curl met a Cloudflare 403 | seekout.com home |
| 2026-11-30 | competitors | pages against Nova off its domain, rival compare pages | Firecrawl search | none |
| 2026-11-30 | audience | customers' sites, legal and case pages, the security guide | curl, then a Firecrawl scrape for the help center shell | the help center list page |
| 2026-11-30 | audience | LinkedIn jobs and company records | LinkedIn guest jobs API by curl, Exa | boards named nova, prosper and volta belong to other firms |
| 2026-11-30 | audience-deep | Reddit threads | opencli reddit read, Firecrawl search excerpts | four Reddit scrapes refused |
| 2026-11-30 | audience-deep | G2, Capterra, Trustpilot, LinkedIn guest job lists | Firecrawl search and scrape | curl refused on the review sites; LinkedIn lists rate-limited, 3 of 6 |
| 2026-11-30 | narrative | site, help, legal pages, blog | curl, server-rendered | none |
| 2026-11-30 | narrative | Product Hunt, G2 | Exa, after curl met Cloudflare and a JavaScript wall | curl on both |
| 2026-11-30 | narrative | Meta and LinkedIn Ad Libraries | Chrome, Playwright held by another chat | Playwright |
| 2026-11-30 | voice | Astro site, stylesheets, blog | curl | none |
| 2026-11-30 | voice | LinkedIn profiles, company page, posts | Exa fetch and search, the fetch raised to 22,000 characters for the posts | none |
| 2026-11-30 | voice | branding format | Firecrawl scrape | derived values differ by page from the stylesheet |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
