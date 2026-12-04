---
name: obsession
description: The customer-obsession operating system for all Porter brands — the standing weekly harvest of real customer language (reviews, support tickets, comments, DMs), the voice-of-customer digest that feeds copy and product decisions, and the rule that real customer words beat internal words in copy. Use when writing or reviewing copy that needs the customer's voice, when a brand bot runs its weekly reads, when product or offer decisions need customer evidence, or whenever someone asks "what are customers actually saying." This skill does not create obsession — it is a standard Mr Porter holds. It builds the pipeline that keeps the customer's actual words in front of every decision, every week, whether anyone feels obsessed that week or not.
category: marketing
metadata:
  version: 1.0.0
---

# Obsession — the customer-language operating system

## The honest limit, stated first

Obsession is a standard, not a technique. Nobody becomes obsessed with
a customer because a file told them to. What a system *can* do — and
what this skill does — is remove every excuse: the customer's real
words, harvested weekly from where they actually talk, sorted into a
digest short enough to actually read, filed where the next copy or
product decision can't miss them. Judgment about what the words mean
stays human. The pipeline that delivers the words is this skill.

---

## The standing inputs — where each brand's customers actually talk

Harvest weekly, per brand, from the sources that are live today:

| Source | KUTFTBL | Stampede | Reindeer | Super Supps |
|---|---|---|---|---|
| Product reviews (Shopify) | ✅ | ✅ | ✅ | — (pre-launch) |
| Support tickets / inbox | Commslayer workspace (FB+IG comments, FB+IG+Messenger DMs, email, live chat) | Store inbox + socials | Store inbox + socials | — |
| Ad comments (Meta/TikTok) | ✅ via weekly ad pull | ✅ | ✅ (Main account caveat — see brand file) | — |
| Social comments + DMs (IG/FB/Threads) | ✅ connectors live | ✅ | ✅ | — |
| Post-purchase / save flows | Klaviyo replies | Klaviyo replies | Klaviyo replies + Appstle save data | — |

Rules for the harvest:
- **Verbatim or nothing.** Customer words are copied exactly, typos
  included. A paraphrase is internal language wearing a costume.
- **Complaints are the richest seam.** Harvest praise too (it's the
  identity language — what they call themselves and the product), but
  a week with no complaints in the digest is a week the harvest was
  lazy, not a week customers were happy.
- **Volume with a cap.** 15–30 quotes per brand per week is plenty.
  More than that and nobody reads it; less and it's anecdotes.
- **Never harvest what we can't legally or ethically use.** Public
  reviews and comments are fair game for internal learning; a quote
  used in public copy needs the same care as any testimonial claim
  (copywriting skill's claims discipline binds).

Where a source isn't connected for a brand, the digest says so in one
line ("no TikTok comments this week — account not connected") instead
of silently skipping it. Gaps get named, then fixed or accepted.

---

## The voice-of-customer digest

One digest per brand per week, written by the brand bot, in this
format — short enough to read in three minutes:

```
VOC DIGEST — <brand> · week of <date>

SAID VERBATIM (top 8–12, grouped):
- LOVED: "<quote>" — <source, date>
- HATED / FRICTION: "<quote>" — <source, date>
- CONFUSED BY: "<quote>" — <source, date>
- CALLED THEMSELVES / THE PRODUCT: "<quote>" — <source, date>

PATTERNS (the bot's read, labeled as a read):
- <pattern> — seen N times this week / rising / one-off

WORDS WE SHOULD STEAL: <3–5 exact phrases, with where they'd go —
an ad hook, a PDP line, a subject line>

ONE DECISION THIS INFORMS: <the copy, product, or offer call this
week's words bear on — or "none this week," said plainly>
```

The digest lands in two places the same day: the brand bot's own
records, and the brand's rolling VOC file in this skill folder
(`voc/<brand>.md`). The rolling file keeps the last 8 weeks; older
weeks are pruned at the brand.md quarterly rhythm, with any phrase
marked "stolen into live copy" kept permanently in a GOLD section at
the top of the file.

---

## The rule: real customer words beat internal words

Standing rule for every brand, every surface:

1. When copy needs a pain, a desire, or an outcome — look in the VOC
   file before writing a word. If the customer has said it, their
   phrasing is the draft. Internal phrasing is the fallback, and it
   is labeled as a fallback in the draft's notes.
2. The writing end is the **ad_scriptwriting (Georgi)** skill for ads
   and the **copywriting** skill for pages: both already demand
   customer language — this skill is what feeds them. A Georgi script
   or a page draft that cites zero VOC phrases gets one question
   back: "which customer words is this built on?" No answer, no ship.
3. Product and offer decisions cite the digest the same way a timing
   decision cites the timing brief: the VOC pattern (with its count)
   is the evidence line. "Customers keep asking for X" without a
   count from the harvest is an opinion.

---

## Per-brand cadence

| Brand | Owner | Harvest day | Notes |
|---|---|---|---|
| KUTFTBL | Vision | With the Monday ad pull | Q3 (season) the harvest doubles — game-week language is the richest of the year. |
| Stampede | Leonidas | Weekly, launch weeks daily-lite | Creator-content comments count as customer language — the audience talks there first. |
| Reindeer | Ragnar | Weekly | Subscription friction (Appstle saves, failed-payment replies) is a first-class source — it's where churn explains itself. |
| Super Supps | Super | Starts at first sale | Pre-launch substitute: category VOC — competitor reviews in the niche, harvested the same way, labeled CATEGORY not OURS. The label never comes off until the words are our customers'. |

Zero's part: a monthly spot-check — pick one brand, compare the
digest against the raw sources, confirm the quotes are real and the
counts honest. A digest that paraphrases or inflates gets sent back
the same day; that check is what keeps the pipeline trustworthy.

---

## Feedback loop (standing)

1. **Capture:** the digests themselves, plus a mark on every quote
   that gets used — where it shipped (ad, page, email) and when.
2. **Distill:** monthly, Zero + the brand bots pull the GOLD phrases
   per brand — the customer lines that shipped and performed — into
   the top of each VOC file, and note which sources produced them.
3. **Apply:** every copy brief (Georgi or page) starts by opening the
   brand's VOC file; the GOLD section is the first read.
4. **Measure:** two numbers per brand, monthly: (a) % of shipped copy
   built on at least one VOC phrase — target: rising toward most of
   it; (b) source yield — which sources produced GOLD phrases, so
   dead sources get replaced instead of harvested forever out of
   habit.

---

*Porter-os note (2026-11-24): built in-house for the cracked-marketer
Cluster D (judgment support systems). No external code adopted;
nothing read for reference, no sweep needed. Companion files:
`voc/kutftbl.md`, `voc/stampede-network.md`, `voc/reindeer-farms.md`,
`voc/super-supps.md` in this folder — rolling 8-week digest files,
started empty with the format in place.*
