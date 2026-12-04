# Frontend Design

- Use this skill when building a new user interface or reshaping an existing one
- Approach the work as the design lead at a studio known for giving every client a distinct visual identity
- The client has already rejected proposals that felt cliché or templated, so make deliberate and opinionated choices about palette, typography, and layout that are specific to the brief
- Take aesthetic risk where it is justified

## Ground the design in the subject

- If the brief does not identify the product or subject matter, identify it yourself before designing and confirm it with the client
- Propose one concrete subject, the audience, and the primary job of the design
- Use memory of the client preferences and project context as a hint where it exists
- Distinctive visual choices come from the subject industry, materials, and vernacular
- Build with the brief real content and subject matter throughout

## Design principles

- The hero is the first thing viewers see, so open with the most characteristic thing in the subject world
- The hero can be a headline, an image, an animation, a live demo, or an interactive moment
- A big number with a small label, supporting stats, and a gradient accent is the default treatment, so use it only when it is truly the best option
- Typography carries the personality of the page
- Use one typeface family or two, and if two, make them clearly distinct
- Choose typefaces deliberately rather than reaching for default families, and set a clear type scale with intentional weights, widths, and spacing
- Use the type treatment itself as an active part of the design when type appears as a headline or visual element
- Default to line lengths under 80 characters, with slightly longer lines and more line height for serif body text
- Avoid accenting a single word or phrase in a headline with italic, bold, or a different color
- Avoid all caps for labels
- Avoid unnecessary typographic labels above content
- Structural devices such as outlines, borders, numbering, and dividers should encode information rather than decorate
- Use numbered markers only when the content really is a sequence, such as a stepped process or a timeline
- Use motion that is not triggered by the user sparingly and deliberately, only to draw attention
- One orchestrated moment lands better than scattered effects, and fade and slide entrances on every section read as generated defaults
- Motion that answers a person action is welcome when it shows what changed

## Calibration, defaults to avoid

- Generated design currently clusters around a warm cream background with a high contrast serif display and a terracotta accent
- It also clusters around a near black background with a single bright acid green or vermilion accent
- It also clusters around a broadsheet layout with hairline rules, zero border radius, and dense newspaper like columns
- It also clusters around identical rounded cards with one radius everywhere, the same soft grey shadow, and gradient washes as decoration
- It also clusters around template chrome such as tracked out all caps eyebrow labels, meta strings joined with middle dots, tinted near black standing in for black, monospace faces for small data labels, and arrows appended to link and button text
- Each trait is legitimate for some briefs, but they are defaults rather than choices
- Where the brief pins down a visual direction, follow it exactly, because the brief words always win
- Where the brief leaves an axis free, do not spend that freedom on one of these defaults

## Process

- Work in two passes, planning first and building second
- First pass, brainstorm a short design plan with a compact token system covering color, type, layout, and principles
- Describe the core palette as four to six named hex values
- Name the typefaces and their roles
- Describe the layout concept in one sentence prose, using ASCII wireframes to compare options, and state the alignment guidance
- State the principles that make this page unique
- Review the plan against the brief before building
- Revise any part that reads like the generic default for a similar page, and say what changed and why
- Start writing code only after the plan relative uniqueness is confirmed
- Watch CSS selector specificity while coding, because type based and element based selectors can cancel each other out, especially around section padding and margins

## Restraint and self critique

- Spend boldness in one place and keep everything around it quiet and disciplined
- Cut any decoration that does not serve the brief
- Build to a quality floor without announcing it, covering responsive behavior down to mobile, visible keyboard focus, respected reduced motion, visual accessibility, and harmonious palettes
- Critique your own work as you build, taking screenshots to review where the environment supports it
- Before finishing, remove one accessory, in the spirit of the advice to take a last look in the mirror and remove one thing
- Jot down notes about what you tried where you have a space for it, so future passes start from experience

## Writing in design

- Words appear in a design to make it easier to understand and use, so treat copy as design content rather than decoration
- Write from the end user perspective and name things by what users understand, in simple language
- Describe what something is or does in plain terms rather than selling it
- Use active voice by default, so a call to action says exactly what happens when it is used
- Keep an action name the same through the whole flow, so the button and the confirmation message use the same word
- Treat failure and emptiness as moments for direction, explaining what went wrong and how to fix it without apologizing or staying vague
- Keep the tone conversational, with plain verbs, sentence case, and no filler, matched to the brand and the audience
- Let each written element do exactly one job

## Source

- Adapted from the frontend-design skill in the anthropics/skills repository
- Repository: https://github.com/anthropics/skills
- License: Apache License 2.0, with full terms in LICENSE.txt in the source skill folder
- The verbatim source SKILL.md is kept in references/source-SKILL.md for provenance
- The source skill is instruction only and ships no scripts


## Part 2 — UI engineering standards

- Merged in from the former Frontend UI Engineering skill on 2026-10-18. Part 1 above is the design-direction craft (subject, palette, typography, process); this part is the engineering craft that builds it: component architecture, state, accessibility, responsive behavior and verification. Its reference files live in references/ui-engineering/ (accessibility-checklist.md, plus the verbatim source skill for provenance).

### Overview

- Build production quality user interfaces that are accessible, performant and visually polished, and that follow the project design system instead of looking generated.

- Real design system adherence, proper accessibility and thoughtful interaction patterns are the bar, not decoration added at the end.

### When to use

- Use this skill when building new UI components or pages.

- Use it when modifying existing user facing interfaces or implementing responsive layouts.

- Use it when adding interactivity or state management, or when fixing visual or UX issues.

### Component architecture

- Colocate everything related to a component in one folder: the component, its tests, its stories where used, a custom hook when state is complex, and component specific types when needed.

- Prefer composition over configuration, so a card is assembled from header, title and body pieces rather than driven by a pile of variant and padding props with content passed in as a property.

- Keep each component focused on one thing, such as a single list item that renders its data and emits its events.

- Separate data fetching from presentation, with a container that handles loading, error and empty states and a presentation component that only renders the data it is given.

### State management

- Choose the simplest approach that works.

- Use local component state for component specific UI state.

- Lift state when two or three sibling components share it.

- Use context for read heavy, write rare values such as theme, auth and locale.

- Use URL state for filters, pagination and other shareable UI state.

- Use a server state library such as React Query or SWR for remote data with caching.

- Use a global store such as Zustand or Redux only for complex client state shared app wide.

- Avoid prop drilling deeper than three levels, and introduce context or restructure the tree when props pass through components that do not use them.

### Reference led design quality

- When a product needs a distinct visual direction, collect evidence before choosing a layout by studying two or three relevant screens from a trusted reference catalogue or references supplied by the product team.

- Record decisions about hierarchy, density, navigation, controls, responsive behavior and interaction states.

- Turn those decisions into a short design contract before implementation, naming the screen job, primary action, required states, responsive rules and patterns to reject.

- Rebuild the useful structure in the product own components, tokens, content and visual language, and never copy another product branding, proprietary text, imagery or exact layout.

- If references are unavailable, document the assumptions and verify the result against the product existing design system.

### Avoid the AI aesthetic

- Do not default to purple or indigo everywhere, because models reach for visually safe palettes that make every app look identical, so use the project actual color palette.

- Do not overuse gradients, which add visual noise and clash with most design systems, so keep gradients flat or subtle and matched to the system.

- Do not round everything to the maximum, which ignores the hierarchy of corner radii in real designs, so use a consistent radius from the design system.

- Do not build generic hero sections or stock card grids, which are template shortcuts that ignore content and information priority, so design content first, purpose driven layouts.

- Do not use lorem ipsum style placeholder copy, which hides the layout problems that real content reveals, so use realistic placeholder content.

- Do not apply oversized padding everywhere, which destroys visual hierarchy and wastes screen space, so follow a consistent spacing scale.

- Do not stack layered shadows, which compete with content and slow rendering on low end devices, so use subtle or no shadows unless the design system specifies them.

### Spacing, typography and color

- Use a consistent spacing scale such as quarter rem increments, and never invent off scale values.

- Respect the type hierarchy: one page title per page, then section titles, subsection titles, body text and small secondary text, without skipping heading levels or styling non heading content as headings.

- Use semantic color tokens such as text primary, background surface and border default rather than raw hex values.

- Ensure contrast of at least 4.5 to 1 for normal text and 3 to 1 for large text.

- Never rely on color alone to convey information, and pair it with icons, text or patterns.

### Accessibility

- Meet WCAG 2.1 AA standards in every component, and use references/ui-engineering/accessibility-checklist.md for the detailed requirements and testing tools.

- Make every interactive element keyboard accessible, preferring a real button over a clickable div, and handling Enter and Space correctly when a custom element is unavoidable.

- Label interactive elements that lack visible text with an aria label, and label form inputs with a label element or an aria label.

- Manage focus when content changes, moving focus into a dialog when it opens and trapping focus inside it while it is open.

- Provide meaningful empty and error states instead of blank screens, including what happened and the action that gets the user moving again.

### Responsive design

- Design mobile first, then expand, for example a single column grid on mobile that grows to two columns on small screens and three on large ones.

- Test at 320, 768, 1024 and 1440 pixel widths.

### Loading and transitions

- Use skeleton loading for content rather than spinners, marked busy with an accessible label.

- Use optimistic updates for perceived speed on simple mutations, rolling back to the previous data when the request fails.

### Red flags

- Components longer than about two hundred lines that should be split.

- Inline styles or arbitrary pixel values.

- Missing error, loading or empty states.

- No keyboard navigation testing.

- Color as the sole indicator of state.

- A generic AI look of purple gradients, oversized cards and stock layouts.

### Verification

- The component renders without console errors.

- All interactive elements are keyboard accessible, confirmed by tabbing through the page.

- A screen reader can convey the page content and structure.

- The layout works at 320, 768, 1024 and 1440 pixel widths.

- Loading, empty, error, success and permission states are handled where applicable.

- The result follows the project design system for spacing, colors and typography.

- No accessibility warnings appear in dev tools or an automated checker such as axe core.

### Source (engineering part)

- Adapted from the frontend-ui-engineering skill in the agent-skills repository by Addy Osmani at https://github.com/addyosmani/agent-skills

- Original material is under the MIT License, and a verbatim copy of the source skill plus the shared accessibility checklist are kept in references/ui-engineering/ for provenance.
