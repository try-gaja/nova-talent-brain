---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Do founders of startups under 100 people bring most of your paid accounts today?
- [ ] Does any search firm of five or more recruiters pay for an agency licence today?

### [[01-foundations/02-audience/02-segments/03-the-rented-recruiting-stack.md]]

- [ ] Do search firms switch for the renewal cost, or for the saturation of LinkedIn?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Is retained executive search the only kind of firm you decline?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Is a senior role open past 45 days your strongest sign that an account will buy?

### [[02-wiki/01-product-marketing/01-context/02-personas/founder-who-recruits/profile.md]]

- [ ] Founder who recruits alone is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-talent-acquisition/profile.md]]

- [ ] Head of talent acquisition is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/agency-owner/profile.md]]

- [ ] Owner of a search firm is our reading of who buys: is it right, and what would you change?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you send five names for a prospect's longest-open role as a deal's first step?

### [[01-foundations/04-narrative/messaging.md]]

- [ ] Does your LinkedIn channel stay within LinkedIn's terms on automation tools?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is Nova Recruiter ISO 27001 certified today, or still in progress as the terms say?
- [ ] Is 1,000 or more the count of companies using Nova Recruiter, rather than 200+?
- [ ] Is the 2.5x reply rate measured against single-channel outreach, and on how many campaigns?
- [ ] Is the 98% time saved measured on your own desk, and over how many searches?

### [[01-foundations/01-identity/identity.md]]

- [ ] Is NGlobal Holding AB, in Sweden, the company that signs Nova Recruiter contracts?
- [ ] Is the team between 11 and 50 people today, as LinkedIn records it?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Was the 2025 round a EUR 3.2M seed, as the About page says, rather than a Series A?
- [ ] Does Lars-Henrik Friis Molin sit on the board today, with no operating title?
- [ ] Is Marina Córcoles or Mercedes Gordo head of delivery today?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Do you still sell executive search, RPO and employer branding beside Nova Recruiter?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Could you publish the agency price per recruiter, since owners skip quote-only vendors?

### [[02-wiki/01-product-marketing/01-context/05-product/product-features.md]]

- [ ] Do you sync both ways with 100 or more ATS platforms, rather than 60?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Should we research other competitors by name beyond LinkedIn Recruiter, Juicebox and Talentium?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
