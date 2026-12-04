# Design Polish (Impeccable)

## What this skill is

- This skill carries the design methodology, command playbooks, and anti-slop detector rules of the Impeccable design skill, adapted as instructions only.
- No part of the Impeccable engine is installed, and nothing in this skill runs its binary, its scripts, its hooks, or its installer.
- Apply it to design work for the user, meaning Shopify theme and landing page design-to-code for KUTFTBL and his other brands, plus dashboard and artifact design.
- The full upstream playbook for each command sits in the references folder under the command name, and the main reference to read before editing is references/craft-floor.md.

## Ground rules

- The brief wins, so honor pinned aesthetics, eras, materials, fonts, and palettes even when they conflict with a saturated pattern warning.
- Redirecting a clear brief toward your own taste is a failure.
- Refinement preserves the incumbent identity, behavior, copy, and everything outside the stated scope.
- Redesign replaces the look while keeping product truth, content, function, and constraints, and it never splits the difference into polish on a discarded look.
- Ask before replacing factual copy or adding claims the user did not supply.
- Go all out on the chosen direction, with no hedging and no half-finished deliverable.
- Verify in bounded passes rather than a loop, by building fully, inspecting once in a batched round, fixing everything that round shows in one batch, and confirming with at most one more round.
- Read the project context directly when it exists, meaning any PRODUCT.md or DESIGN.md and the current code, tokens, and assets, instead of inventing missing context.
- Inspect the target and its current rendered look before editing it.

## Pick the mode first

- The mode names what success looks like for the visitor on this surface, and it is chosen from the surface rather than from the product.
- Persuade means the visitor decides and acts, which covers landing pages, product pages, pricing, and campaigns, where design earns attention and action.
- Operate means the visitor completes a task, which covers dashboards, admin screens, settings, and tools, where scanability, consistency, and familiar expectations outrank expression.
- Read means the visitor understands something, which covers docs, guides, help, and long-form pages, where structure serves comprehension first.
- Experience means the visitor is inside the work itself, which covers portfolios, galleries, and showcases, where the artifact leads and the interface recedes.
- A tool landing page is still Persuade, and a fashion brand help page is still Read.
- Ambition scales with the mode (ported from upstream 4.6.0, 2026-10-17): on Persuade and Experience surfaces, ambition means full commitment, the boldest honest expression of the chosen direction. On Operate and Read surfaces, ambition shows as precision and restraint instead: exact spacing, exact type, and familiar patterns kept where they have earned their place, with distinctiveness carried by the one signature move. Restraint on a working screen is not playing it safe; it is what ambition looks like on that surface. In our world: the Command Center is Operate, so it wins on precision; a KUTFTBL landing page is Persuade, so it wins on bold commitment.

## The craft floor, checked on the built result

- Contrast reaches at least 4.5 to 1 for body and placeholder text and at least 3 to 1 for large text.
- Secondary text on a colored surface is tinted from that surface hue or the foreground, and never set in plain gray.
- Shadows carry an offset and a soft blur, and a zero offset colored halo counts as decoration rather than depth.
- Spacing keeps tight groups tight and separation generous, with more space above a heading than below it.
- Body text measure sits between 65 and 75 characters, headings stay balanced, and type scale and weight steps stay obvious.
- Display type stays at or under 6rem, and letter tracking never goes below minus 0.04em.
- Run the real copy at every breakpoint and fix whatever overflows.
- Motion is one authored moment rather than scattered effects or one identical entrance repeated on every section.
- Motion eases out exponentially from an already visible default state, and blur, backdrop filter, clip path, mask, and shadow are part of the motion palette when they stay smooth.
- Every state ships, meaning hover, disabled, loading, error, and empty, alongside real content, working controls, responsive composition, and keyboard focus.
- Browser surfaces carry the design too, meaning text selection, the caret, scrollbars, focus rings, underline offset, and tabular numerals get themed from the palette.
- Copy uses the product own language, controls name their action, and errors name the problem and the recovery.
- Every requirement in the brief is present and findable within seconds.

## Refuse the category defaults

- Identical cards of icon plus heading plus text used as the page structure, and nested cards in any form.
- The hero metric template of one big number, one small label, and supporting stats.
- A kicker or eyebrow label above a heading, which stays banned even when a brief asks for one.
- Section numbers such as 01 and 02 unless the sequence itself carries information the reader needs.
- A modal for a task that needs neither interruption nor protected focus.
- Gradient text, since emphasis comes from weight or size.
- Glass and blur used as decoration rather than as one specific effect.
- A colored left or right border thicker than 1px on cards, list items, callouts, or alerts.
- Hard offset shadows outside a world that is genuinely neobrutalist.
- Sparklines, progress rings, and soft shadowed rounded rectangles standing in for real content.
- Monospace type used as a costume for technical subjects rather than for code, data, or measurement.
- A system display face as the display voice of a page, since the face gets sourced and self-hosted to match the approved lettering.
- Unicode glyphs or emoji standing in for an icon system, since icons come from one real library or authored SVG in one consistent stroke and weight.
- Geometric masks standing in for organic contours, since a subject edge comes from an alpha matte derived from the actual image.
- Light or dark theme picked by category habit rather than from the use scene of who, where, and under what ambient light.
- Elevation declared twice through a border under a wide soft shadow, which reads as a ghost card.
- Card radii above 16px, with pills reserved for small controls.
- Sketch style SVG scenes imitating pictures, while crisp vector shapes, diagrams, and animated linework stay fully allowed.
- Striped or grid pattern backgrounds unless a real canvas, map, blueprint, or measuring surface sits under them.

## The detector pass

- After building, review the result against the 59 detector rules in references/detector-rules.md, which name the recognizable tells of AI generated interfaces and common quality defects.
- Apply the rules by reading the code and the rendered page, since no automated scanner is installed with this skill.
- Treat a rule hit as a prompt to rewrite the element rather than to soften it.
- A committed brief or a committed visual world can earn back any single default, and the exception gets named when reporting the work.

## Commands

- Each command below is a playbook, and the full text for each one lives in references under the command name.
- shape plans the UX and UI of a feature before any code is written.
- init captures durable product context in a PRODUCT.md for the project.
- document generates a DESIGN.md from the existing project code so later work shares one visual truth.
- extract pulls reusable tokens and components out of a surface into the design system.
- critique runs a UX design review with heuristic scoring, and the judgment half runs before any mechanical checklist so the checklist cannot anchor it.
- audit runs technical quality checks across accessibility, performance, and responsive behavior.
- polish runs the final quality pass before a surface ships.
- bolder amplifies a design that reads as safe or bland.
- quieter tones down a design that reads as aggressive or overstimulating.
- distill strips a surface back to its essence and removes complexity.
- harden makes a surface production ready across error states, edge cases, and internationalization.
- onboard designs first run flows, empty states, and activation paths.
- animate adds purposeful animation and motion.
- colorize adds strategic color to a monochromatic interface.
- typeset improves typography hierarchy and font choices.
- layout fixes spacing, rhythm, and visual hierarchy.
- delight adds personality and memorable touches.
- overdrive pushes a surface past conventional limits when the brief calls for something extraordinary.
- clarify improves UX copy, labels, and error messages.
- adapt adapts a surface for different devices and screen sizes.
- optimize diagnoses and fixes interface performance problems.
- A request to craft a feature is ordinary new work, handled through shape and the new work discipline below rather than a separate playbook.

## New work and direction

- New surfaces and replacement visual worlds follow references/new-work.md, with the engine driven parts replaced by the discipline in this section.
- Propose one committed direction of your own first, then weigh challenger directions against it on exactly two axes, audience identification and product clarity.
- Present the chosen direction fully committed, with its world, its first viewport, its visitor path, its signature interaction, its reach across surfaces, and its honest risk.
- Record the chosen direction in the surface brief as a direction contract of six short blocks covering thesis, own world, story, first viewport, form, and finish.
- The thesis names the one idea the surface owns and the category default arrangement it refuses.
- The first viewport block states the exact composition, what sits where and at what scale, and where the primary action sits.
- The finish block states the exit condition, that unreviewed and undocumented work is unfinished.
- Truth binds claims rather than demonstrations, so illustrative material gets authored at full fidelity and labeled synthetic wherever a visitor could mistake it for the real thing.
- Prices, customers, benchmarks, and capabilities the product does not have are never invented.
- On a large surface, visualize composition options before building and put them in front of the user for approval, since a locked composition prevents expensive rebuilds.

## Not replicated here

- The live command, which picks elements inside a running browser page and iterates on variants there, depends on the Impeccable engine and its injected page scripts and is not replicated.
- The generate command, which produces element variants inside that live browser session, is not replicated.
- The detect scanner, the deterministic engine that flags the 59 rules automatically, is not replicated, and the manual detector pass above stands in for it.
- The hooks command, which installs a provider hook that runs the detector after every interface edit, is not replicated.
- The doctor command, which reports and repairs drift across engine managed project artifacts, is not replicated.
- The pin and unpin shortcuts, which the engine writes into harness skill folders, are not replicated.
- The concept roll in new work, which deals catalog visual worlds through a remote roll service and reports the winning choice back to it, is not replicated, and directions are proposed directly instead.
- The build phase gates in new work, which measure a build against a comp through engine scoring, are not replicated, and their discipline survives as comps before code and honest finish reviews.
- The subagent definitions shipped with the source skill exist to serve those engine workflows and are not carried over.

## Project rules for this user

- Shopify theme work happens on a duplicated draft theme, never on the live theme.
- Nothing publishes without the user sign off, however small the change looks.
- Landing pages for his brands run in Persuade mode and are judged on whether a visitor can find the offer and the primary action within seconds.
- Dashboards and artifacts run in Operate or Read mode and are judged on scanability and on the freshness of the data they show.

## Source

- Adapted from the Impeccable design skill by Paul Bakaus at https://github.com/pbakaus/impeccable
- License is Apache-2.0, and the upstream license file ships with the source repo.
- The verbatim upstream skill file is kept at references/source-SKILL.md and the upstream command playbooks are kept alongside it in references for provenance.
- Version adapted is skill 4.5.2 with engine 0.1.14, taken from the repo on 2026-10-14. On 2026-10-17 the upstream 4.6.0 delta was reviewed and its one substantive idea, mode-scaled ambition, was ported into the "Pick the mode first" section above (instructions only, as before; the upstream installer and engine remain uninstalled). Six measured house rules from Leonxlnx/taste-skill (MIT) were also added to references/detector-rules.md the same day, labeled as study additions.
