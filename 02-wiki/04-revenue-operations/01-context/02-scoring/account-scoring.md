---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-30
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://www.novarecruiter.ai/customers · 05-projects/complete-your-brain/history.md -->

**How well an account fits Nova Recruiter, from 0 to 100, read from outside with nobody on a call.** [HYPOTHESIS] The weights are ours, built on 2026-11-30 from the ten named customers, the built-for pages and the pricing page, and they are re-derived after the first 20 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Spain or Italy, **10** | the rest of Europe, the United Kingdom or the United States, **5** | outside, **0** |
| 2 | Business model | a venture-backed technology company, or a contingent search firm placing technology, finance or sales roles, **5** | a professional services firm or a corporate, **3** | unrelated, **0** |
| 3 | Size | the band of its segment, **25** | one band out, **13** | too small or too large, **0** |
| 4 | Roles they hire | senior, technical or commercial roles with public profiles, **10** | generalist white-collar roles, **5** | frontline roles hired by the hundred, **0** |
| 5 | The role that opens the door | present and recently arrived, **10** | present, **5** | absent, **0** |
| 6 | The technographic tell | LinkedIn Recruiter in use, read from recruiter titles and job ads, or an AI sourcing tool named in a job ad, **20** | an ATS visible on the careers page, Greenhouse, Ashby, Lever, Teamtailor or Workable, **10** | none, **0** |
| 7 | Funding or momentum | a round in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 8 | Open roles | ten or more open roles on the careers page or LinkedIn, **10** | three to nine, **5** | fewer than three, **0** |

Row 3, by segment: A, 10 to 300 employees; B, 2 to 20 recruiters on the team; C, 5 to 50 recruiters at the firm. Row 5, by segment: A, a founder or CEO who posts about hiring; B, a head of talent acquisition or VP People; C, the owner or managing partner.

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the headquarters country on the LinkedIn company record |
| Business model | the industry on the LinkedIn record, Crunchbase or Dealroom for venture backing, the firm's own site for contingent search |
| Size | the LinkedIn headcount; the people with recruiter or talent titles on LinkedIn for B and C |
| Roles they hire | the titles on the careers page and LinkedIn jobs |
| The role that opens the door | LinkedIn profiles, the start date of the current role |
| The technographic tell | job ads that name LinkedIn Recruiter or another sourcing tool; the domain of the careers page, jobs.ashbyhq.com, boards.greenhouse.io, jobs.lever.co |
| Funding or momentum | Crunchbase, Dealroom, the press release of the round |
| Open roles | the count of open roles on the careers page or LinkedIn jobs |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
