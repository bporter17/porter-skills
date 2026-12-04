# Cold Email Launch Kit

- Use this skill when setting up cold email, diagnosing why mail lands in spam, checking SPF, DKIM, DMARC or MX records, planning an outreach campaign or follow-up sequence, warming up new inboxes, or running a pre-send deliverability check.

- Work in the order below because deliverability compounds and early mistakes are expensive to undo.

- Follow the user's outreach infrastructure plan at `~/workspace/outreach-email-infrastructure-plan.md` for domain, inbox, warm-up and volume decisions whenever that plan exists.

## Check the domain first

- Run the DNS check with `bash scripts/dns-check.sh <sending-domain> <dkim-selector>` before any fix work and before every campaign.

- The script only reads public DNS with dig or nslookup and prints PASS, FAIL and WARN lines for SPF, DKIM, DMARC and MX.

- Treat each FAIL line as a fix-list item and re-run the script after every DNS change and again at 24 hours to catch propagation problems.

- Never invent a DKIM selector and instead ask the user for theirs or try the common defaults `google`, `selector1` and `k1`.

## Fix authentication

- Publish exactly one SPF record per domain because two SPF records on one name are treated by some receivers as no SPF at all.

- Merge every sending service into that single record as an `include:` entry and keep the record under the 10 DNS lookup limit.

- Use 2048-bit DKIM keys where the provider offers a choice and enable signing in the mail admin console after publishing the record because records alone do nothing until toggled on.

- Start DMARC at `p=none` with `rua=` aggregate reporting and tighten toward `p=quarantine` only after about 60 clean days of the user's own mail passing.

- Add a custom tracking domain through a CNAME record so tracking links never point at the sending platform's shared domains.

- Read DMARC aggregate reports weekly to confirm that only approved services send as the domain and that all of them align.

## Ground rules

- Never send cold outreach from a primary domain or from the user's personal mailbox because cold mail burns sender reputation and the damage must stay on throwaway secondary domains.

- Never use purchased or scraped lists because they are the top source of bounces and spam traps.

- Verify every list before sending and drop invalid addresses and unconfirmed catch-all addresses.

- Never launch a campaign or send a single cold email without the user's explicit approval.

- Never promise perfect inbox placement and instead maximize the signals the user controls and measure the rest.

## Domains and inboxes

- Keep each workstream on its own secondary domains and its own inboxes so one workstream can never burn the other.

- Buy domains and inboxes inside Instantly as the user has decided, using its done-for-you domains and pre-configured mailboxes so domains, inboxes, warm-up and sending stay on one platform.

- Confirm before any purchase completes that the domains are registered in the user's name and transferable out of Instantly if he ever leaves the platform.

- Redirect each secondary domain to the matching real site so a recipient who checks lands somewhere legitimate.

- Start with pilot sizing of 2 to 3 inboxes per domain and scale by adding inboxes rather than by pushing one inbox harder.

- Give every mailbox a real sender name, a real photo and a real signature so it passes the would-a-human-reply test.

## Warm-up

- The source skill bans warm-up pools and prescribes a 21-day manual warm-up schedule, and that section is superseded by the user's decided plan and does not apply.

- Warm up through Instantly's built-in warm-up network instead of any manual routine.

- Join every inbox to the warm-up network on the day it is created.

- Allow a minimum of 2 to 3 weeks of warm-up before the first cold email goes out.

- Keep warm-up running at roughly 20 to 30 percent of volume permanently after launch.

- Keep the source warm-up checklist in `references/references/warmup-checklist.md` as provenance only, while its weekly DNS re-check habit still applies.

## Volume and monitoring

- Cap sending at 30 cold emails per inbox per day at steady state.

- Ramp from about 10 emails per inbox per day in the first sending week and add about 10 per week until the cap is reached, and only while metrics stay green.

- Send Tuesday to Thursday inside recipient local business hours and spread sends with randomized gaps.

- Keep cold mail plain text with no attachments, no images, no link shorteners and at most one link.

- Remove any hard bounce from every list on the same day and log it because bounces are a quality signal receivers grade.

- Pause a campaign at once when the bounce rate passes 3 percent or spam complaints spike, then diagnose list quality or volume before resuming at half volume.

- Keep spam complaints under 0.3 percent and target under 0.1 percent because Google, Yahoo and Microsoft now reject non-compliant bulk mail outright.

- Review Google Postmaster Tools weekly for domain reputation and spam rate.

- Check seed inbox headers weekly for SPF PASS, DKIM PASS and DMARC PASS.

## Pre-send checklist

- Run this checklist before every campaign and stop on any failed item.

- DNS still passes on a fresh run of `scripts/dns-check.sh`.

- Every address on the list was sourced this month and verified, and you can say why this person in one sentence.

- The first line of every email references something true about the recipient rather than a template token that could be wrong.

- No link shorteners appear anywhere and there is at most one link, a real URL on the custom tracking domain.

- Mail is plain text or minimal HTML with no tracking pixel on the first touch where avoidable.

- The from-name is the real person sending and replies route to a monitored inbox.

- A working one-click unsubscribe is present and opt-outs are honored within 2 days.

- Today's planned volume stays inside the ramp and the per-inbox cap and is spread across hours.

- A bounce plan is ready so any hard bounce is removed everywhere and logged the same day.

- Yesterday's replies are answered before any new sends go out.

## Write the outreach

- Use the three sequences in `references/references/sequences/` and keep every email plain text, under about 120 words, with one question per email and a real signature.

- Use the problem-first sequence of 4 emails when a specific and verifiable problem can be named for the prospect.

- Use the referral-intro sequence of 3 emails when a real mutual context exists.

- Use the trigger-event sequence of 3 emails when a funding, hiring or launch event creates a timely reason to write.

- Space follow-ups 3 to 4 business days apart and make each follow-up carry new information rather than a bare bump.

- Follow the 15-minute personalization SOP in `references/references/sequences/personalization-SOP.md` for every first touch.

- Replace every bracket token with something true, and drop the prospect when a token cannot be filled honestly.

- Never invent a client, a result or a shared acquaintance.

## Handle replies

- Answer an interested reply within the same working day and offer two concrete time options.

- Treat any reply, including a polite no, as a deliverability win and log its content in the tracker.

- On any remove-me request, reply once to confirm, mark the prospect opted-out, and never email that address again.

- Flag positive replies to the user the same day and route them into the workstream's existing follow-up flow.

- Handle unsubscribes and negative replies silently and suppress them permanently across every tool.

## Track prospects

- Keep one row per prospect in a CSV tracker with source, personalized hook, status, step and next step, using the template in `references/references/tracker/tracker.csv`.

- Use the statuses sent, replied, meeting, nurture and opted-out so sequence steps and reply handling stay consistent.

- Log the date each trigger or hook was found and refresh lists monthly because stale signals read as careless.

## Guardrails

- The DNS check script only reads public DNS, never sends mail and needs no credentials.

- Make DNS changes only at the user's DNS provider or inside Instantly, and always give exact copy-paste records rather than guessing existing values.

- Keep every purchase, including domains, inboxes, platform tiers and verification credits, behind the user's explicit approval.

## Source

- Adapted from the cold-email-kit skill in the zicula/skills repository at https://github.com/zicula/skills

- Original work is Copyright (c) 2026 Zicula and is used and modified under the MIT License.

- The full license text and the unmodified source files are kept in the `references/` folder as provenance.

- Adaptation note: the warm-up, domain sourcing, inbox sourcing and volume sections were aligned to the user's Instantly-based outreach infrastructure plan on 2026-10-15, while the DNS checks, launch order, pre-send checklist, sequences, personalization SOP and reply-handling rules are carried over from the source.
