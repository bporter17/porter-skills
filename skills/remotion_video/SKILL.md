---
name: remotion_video
description: Produce deterministic, brand-exact videos in code with Remotion — templated ad variants, offer/stat cards, kinetic type, captions, batch renders from data. Use when a content-system task needs a rendered MP4 that must be reproducible and editable (not AI-generated footage). Entry point: this file routes to the official Remotion sub-skills under skills/.
---

# Remotion Video Production (Porter-os)

Provenance: official Remotion skills (github.com/remotion-dev/skills), installed
2026-10-18 on Mr Porter's approval after Zero's static security sweep — CLEAN
(instruction content + template assets; the repo's root package.json carries no
install hooks; repo maintenance scripts were NOT installed; the maps and saas
sub-skills were excluded as out of scope).

## What this is for

The editing/render leg of the content system (pipeline stage 5). Remotion renders
video from React code: exact brand colors, exact text, exact timing, re-renderable
forever, and batch-renderable (one template + a data file = many variants).
It does NOT generate photoreal footage — generation is the Higgsfield leg;
this leg assembles, animates, captions, and renders.

## Sub-skills (under skills/)

- remotion-best-practices/SKILL.md — the router; start here for any Remotion task.
- remotion-create — new video / new project.
- remotion-markup — writing and structuring compositions.
- remotion-multimedia — images, video, audio, fonts inside compositions.
- remotion-captions — caption/subtitle workflows.
- remotion-render — rendering and delivery.
- remotion-studio — preview/iteration in Remotion Studio.
- remotion-interactivity, remotion-docs, remotion-upgrade — support topics.

## Prerequisites per seat

- Node.js + a Remotion project on the seat doing the render. Zero's VM and
  ONE's box can host it; the Mac Studio has NO Node installed yet (Mr Porter's
  install, pending) — DOT cannot render until then.
- Local renders cost no credits. Any hosted render service is a spend — $0 law,
  Mr Porter's approval first.

## Porter-os rules

- Verify before delivery: extract frames and inspect the render (the design
  delivery standard applies — detail must read at display size).
- Brand inputs come from the brand's record (colors, fonts, claims) — never
  invent brand facts inside a template.
- Templates built for a brand become part of that brand's golden set: changes
  re-render the golden cases before use (content spec standard S2).
