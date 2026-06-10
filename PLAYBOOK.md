# The Complaint-Driven First Customers Playbook

> Your first 25 customers have already introduced themselves. They did it in public,
> in their own words, sometime in the last 90 days. This playbook is the system for
> finding them, scoring them, and starting the conversation — without ads, without
> an audience, without spamming anyone.

**Who this is for:** founders with a working product and zero (or near-zero) paying users.
**What it costs:** ~45 minutes a day for two weeks. $0.
**Where it comes from:** a [r/microsaas thread](https://www.reddit.com/r/microsaas/comments/1to662l/) where a founder reported closing **~20% of DMs** sent to people who had "publicly complained twice about the same problem in the last 90 days." We systematized that comment, used it to launch our own product, and wrote down everything that worked.

---

## The core insight

Cold outreach fails because of *relevance debt*: you're guessing that the recipient has the problem. Complaint-driven outreach removes the guess. When someone wrote, in public, "I'm so tired of [the exact problem you solve]", three things are true:

1. **They have the problem** (no qualification needed)
2. **They talk about it in writing** (they'll read your DM)
3. **They've already articulated it** — which hands you the first line of your message *in their own words*

You're not interrupting a stranger. You're answering someone who asked.

---

## Step 1 — Write your complaint dictionary (20 min, once)

Before searching, write down how your problem *sounds* when real people vent about it. Not your marketing copy — their words.

For each of these, write 3–5 phrasings:

| Bucket | Example (for a screenshot-tool SaaS) |
|---|---|
| **Direct complaint** | "making app store screenshots is such a pain" |
| **Tool frustration** | "the tool I used was a nightmare, templates behind a paywall" |
| **Help request** | "what do you use to create app store screenshots?" |
| **Status confession** | "my listing converts nobody, zero ratings so far" |
| **Adjacent struggle** | "launched 3 weeks ago, 0 installs" |

Rules:
- Use words a frustrated person types, not category jargon ("CRM" → "spreadsheet hell")
- Include misspellings and casual forms; complaints aren't proofread
- Steal phrasings from every complaint you find — the dictionary compounds

## Step 2 — Hunt (15 min/day)

Work the sources in this order. **Window: last 90 days, prioritize last 14.**

**Reddit (highest yield for SaaS/indie):**
- `site:reddit.com "<phrase>"` on Google with Tools → Past month
- Reddit search itself, sorted by New, in the 5–10 subreddits where your users hang out
- The gold pattern: someone asking the same question in **multiple subreddits the same day** — that's a person actively shopping for a solution *right now*

**Hacker News:**
- [hn.algolia.com](https://hn.algolia.com) — search your phrases, filter by date. "Ask HN" posts are complaint goldmines.

**X / Twitter:**
- Search `"<phrase>" -filter:links` (people venting don't paste links), Latest tab.

**Anywhere else your niche complains:** GitHub issues of competitor tools, Discord servers, niche forums, app store reviews of incumbent apps (1–3 stars = a complaint feed).

Log every hit. A row = permalink, username, date, verbatim quote, where else they posted.

## Step 3 — Score the signal (5 min)

Not all complaints are equal. Score each lead:

| Signal | Stars |
|---|---|
| Complained about the same problem **2+ times in 90 days** | ★★★ |
| Asked for help in **multiple places the same day/week** | ★★★ |
| Named (and trashed) a competitor tool | ★★★ |
| Single complaint, specific and recent (<14 days) | ★★ |
| Single complaint, older or vague | ★ |

Work ★★★ first. One ★★★ lead is worth ten ★ leads. The original thread's 20% close rate came from the "complained twice" filter — that's the load-bearing part, don't skip it.

## Step 4 — Write the DM from *their* words (10 min for 5 DMs)

The template that works:

```
[Their problem, in their words] + [you saw it where they said it]
[One sentence: what you built / how it addresses exactly that]
[Zero-risk ask: feedback, free try, or pay-after-delivery]
[A real question — give them something easy to answer]
```

Example (real, anonymized):

> Your "constant bugs and templates behind a paywall" line is exactly why I built X.
> Device frames + custom text are the core free flow, not the upsell. For your
> fasting tracker: drop the raw screenshots in and the pack comes out sized for Play.
> If anything feels paywalled-when-it-shouldn't-be, tell me and I'll fix it — that
> complaint is the reason the product exists.

Hard rules:
- **No link in the first message** unless they asked "what do you use". Links go in reply #2, after they answer. (Reddit also shadow-filters link-heavy DMs from young accounts.)
- **Quote them.** The first 10 words must prove you read their post.
- **One message, one idea, one question.** No feature lists.
- **Offer the risk-reversal**: free sample, pay-after-delivery, "only if it's useful". At zero users, trust is the product.
- Never DM and publicly reply to the same person about the same thing. Pick one. Both = stalker vibes.

## Step 5 — Cadence & hygiene (the part that keeps your account alive)

- **3–5 DMs/day, max.** More gets your account flagged and your offer category-poisoned.
- Reply publicly (value-first, no link) where a public answer helps the whole thread; DM where it's personal. Public replies compound — they're visible to every lurker with the same problem.
- Track everything in one table: target, date, channel, status, reply. Follow up **once** after 4–5 days, never twice.
- Expect: ~50% open, ~20–30% reply if your scoring was honest, close rate depends on your offer. If replies < 10%, your dictionary is off — go back to Step 1 and steal more of their actual words.

## Step 6 — Turn every win into public proof

Each happy reply is an asset:
- Ask: "would you mind saying that in the thread where we met?" — social proof in front of the exact audience that has the problem
- Anonymized before/after numbers make the best build-in-public posts
- A free sample done for a visible community member beats $500 of ads (we got our first inbound this way — the OP of a 150-comment thread replied to a free sample built on *his* pain point)

## Step 7 — Make it a loop, not a sprint

Weekly rhythm that compounds:

| Day | Action |
|---|---|
| Mon | Refresh hunt (Step 2) on last week's dictionary, score new leads |
| Tue–Fri | 3–5 DMs/day + 1–2 public value replies |
| Fri | Follow-ups (one per pending lead >4 days), update tracker |
| Weekend | Add every new phrasing you saw to the dictionary; one build-in-public post |

After two weeks you'll have ~40 highly-scored conversations started. If your product solves the problem, math does the rest.

---

## Templates in this repo

- [`templates/dm-templates.md`](templates/dm-templates.md) — 6 DM skeletons by complaint type
- [`templates/scoring-sheet.md`](templates/scoring-sheet.md) — the lead log + star rubric, copy-paste ready
- [`templates/complaint-dictionary.md`](templates/complaint-dictionary.md) — fill-in worksheet for Step 1

## The done-for-you version

This playbook is the manual method. If you'd rather skip to the conversations:
**[ComplaintScout](https://lgdlcs.github.io/complaintscout/)** does Steps 1–4 for you — 25 scored leads who publicly complained about *your* product's exact problem (last 90 days) + a DM draft for each, written from their own words. **$19, delivered in 48h, pay only if it's useful.** Until June 24: [founding-backer terms](https://lgdlcs.github.io/complaintscout/#back) (4 reports for $49, lifetime 35% off, $0 today).

---

*Built in public by [Alt-Tab Studio](https://lgdlcs.github.io/complaintscout/). PRs welcome — especially new complaint-dictionary buckets and source ideas. If this got you a customer, a star helps the next founder find it.*
