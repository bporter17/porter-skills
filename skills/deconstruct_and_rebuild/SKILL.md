# Deconstruct and Rebuild

## When to use this skill

- **Auto-trigger (standing instruction, Mr Porter 2026-10-17):** whenever Mr Porter sends a screenshot, image, video, link, or ad with copy-like intent — "copy this," "make this just like this but with my product," "clone this landing page," "same video but change the face," or any equivalent phrasing — run this skill automatically. He does not name the skill and is not asked to confirm the workflow; the request itself is the trigger. Teardown first, then the editable rebuild, delivered without making him ask twice.

- Use it when Mr Porter wants to understand how a website, landing page, web app, or ad was put together, and wants an original version of his own built from that understanding: a competitor landing page, a high-converting ad and its landing page, a funnel, a product page, a pricing page, a signup flow.

- Use it for creative and structural intelligence: what the page is made of, how it persuades, how the pieces connect, and what it would take to build an equivalent of our own.

- Do not use it for ordinary work on a source repository we own or have full source for; read that code directly. This skill is for targets known only by what they ship to the public.

## Scope and the IP line

- In scope: anything a target serves publicly to a browser: pages, landing pages, web apps' public behavior, ad creative plus the landing page it points to, saved network captures (HAR) of public flows.

- Out of scope: compiled binaries and desktop or mobile apps. Deconstructing those needs Ghidra-class decompiler tooling, which is a separate decision for Mr Porter, not part of this skill.

- The rebuild is original work built FROM the teardown. Never copy the target's code, copy, images, or creative assets into a rebuild, and never lift distinctive branded elements. Structure, patterns, techniques, and evidence-backed facts about how something works are fair to learn from; the target's actual expression is theirs. When a teardown observation would only be usable by copying (exact headline wording, a proprietary image), record it as an observation in the teardown and write original material in the rebuild spec.

- Respect access boundaries: analyze only what the target serves to an ordinary visitor. No credential use, no paywall or login bypass, no probing for non-public endpoints. If the interesting part of a flow sits behind a login we do not have, that part is an unknown, recorded as such.

## Inputs to request

- Ask for the target: a URL, an ad (link, screenshot, or the account/library it ran in), or a saved capture. One target per deconstruction unless Mr Porter asks for a comparison set.

- Ask what the rebuild is for when it is not obvious: a like-for-like page of ours, a better version, or just intelligence on how they do it. The answer changes how deep the rebuild spec goes.

- Note any constraints he states up front (brand, offer, deadline) in the teardown header, so the rebuild spec inherits them instead of inventing its own.

## Method

- Work the eight steps in order, and keep the evidence discipline throughout: every material claim in the teardown names the artifact it was observed in, every inference is labeled as an inference, and everything not established goes in the unknowns list rather than being guessed at.

- Read statically before observing behavior. Fetch and read first; use interactive browsing or runtime observation only for questions the static record cannot answer, and never describe something read in source as if it were seen running.

- Work summary-first: build the inventory before interpreting any single part, so conclusions rest on the whole target rather than the first striking element.

### Step 1 — Inventory and capture

- Record the target URL and capture date, fetch the page, and inventory what came back: documents, stylesheets, scripts, fonts, images, and any network or HAR evidence available. Save what the later steps will cite; a claim whose artifact was not captured cannot be checked later.

### Step 2 — Static read

- Read the served HTML structure, the CSS approach (utility classes, a framework stylesheet, hand-rolled), the JavaScript bundles (names, sizes, obvious module boundaries), and the meta and structured data (title, description, Open Graph, JSON-LD). Note source maps when they are shipped, since they can recover original source structure.

### Step 3 — Tech fingerprint

- Identify the framework or CMS, analytics and trackers, the checkout or payment stack, form and CRM endpoints, fonts, and hosting or CDN clues. Each identification carries its evidence — the script URL, meta tag, header, cookie name, or markup pattern it was read from. A fingerprint without named evidence does not go in the teardown as a fact; it goes in as an inference or an unknown.

### Step 4 — Structure map

- List the page's sections in served order, inventory the components (nav, hero, proof strip, feature blocks, pricing table, FAQ, footer), and note responsive behavior and anything that changes between mobile and desktop captures when both are available.

### Step 5 — Copy and persuasion breakdown

- Break down the hook, the core promise, the proof elements (numbers, testimonials, logos, guarantees), the offer structure (price framing, bonuses, urgency), and the CTA pattern (wording as a pattern, placement, repetition). Summarize and characterize; quote only the shortest fragments needed to identify a pattern, and never transcribe the page's copy wholesale.

### Step 6 — Behavior and flow

- Map the user journey: entry, scroll path, interactions (menus, tabs, calculators, quizzes), forms and their fields, funnel steps, and where each CTA leads. Distinguish what the static record proves (links, form actions, handlers present in the code) from what was actually observed in a live pass, and label each accordingly.

### Step 7 — Evidence and unknowns

- Assemble the finding ledger: each material conclusion, its evidence artifact, and its confidence — observed or inferred. Then list the unknowns explicitly: what could not be established from the public record (server-side logic, post-login behavior, true conversion data, A/B variants not served to us) and what would be needed to resolve each.

### Step 8 — Rebuild spec

- Write the original implementation plan: the sections and components to build and their order, the design tokens to extract or define (colors, type scale, spacing, radii — measured from the target's CSS as values, expressed as our own tokens), the behavior to implement, and build notes a builder can execute from — written for Zero, or for DOT/Codex when the build is handed to the Studio desk. The spec describes an original build informed by the teardown; it contains no copied code, copy, or assets from the target.

- **The rebuild ships EDITABLE (standing standard, Mr Porter 2026-10-17):** the deliverable is never a flattened copy. Product shots, photos, faces, headlines, body text, prices, and brand marks sit in clearly swappable slots/placeholders, so Mr Porter can drop in his product, his photos, and his words and make it his for his brand and use case. For a page: an editable artifact/file with named replaceable regions. For a video reference: the teardown covers hook, shot list, pacing, and structure, and the rebuild is an original production plan (or generated video) using his product and his chosen face/person — never the source footage re-skinned.

## Output convention

- Write one folder per target at `~/workspace/deconstructions/<slug>/`, where the slug is the target's short name in kebab-case. Every deconstruction produces exactly two files.

- `teardown.md`: a header (target, URL, capture date, what the rebuild is for), then the inventory, static read, tech fingerprint with evidence, structure map, copy and persuasion breakdown, behavior and flow, and the evidence-and-unknowns ledger closing the file.

- `rebuild-spec.md`: the buildable plan from Step 8 — components in build order, design tokens, behavior notes, and open questions for the builder. It must stand alone: a builder who never saw the target can build from this file plus our own design system.

## Per-step checklist

- Capture saved and dated before any interpretation begins.

- Every tech-fingerprint entry names its evidence artifact.

- Structure map covers the full page in order, not just the hero.

- Copy breakdown characterizes patterns; no wholesale transcription.

- Flow claims labeled observed versus read-from-source.

- Unknowns list is explicit and nonempty whenever anything was not established; "none" is stated only when true.

- Rebuild spec contains zero copied code, copy, or assets from the target.

- Both output files exist in the target's folder before the work is reported done.

## Attribution

- The evidence discipline in this skill — observation, inference, and unknown kept separate; summary-first reading; conclusions tied to named artifacts — is adapted from REA (Reverse Engineer Anything, MIT License, github.com/morluto/rea). The method is re-expressed here in our own words for our own tools; no REA code is used or required.

## NOT FOR
- NOT FOR targets whose substance sits behind a login, paywall, or credential we do not hold — record that part as an unknown; never bypass access controls to complete a teardown.
- NOT FOR producing a rebuild that copies the target's code, copy, images, or branded elements — the rebuild is original work built from the teardown's structure and evidence only.
- NOT FOR ordinary work on repositories or pages we own and have full source for — read that source directly instead.
