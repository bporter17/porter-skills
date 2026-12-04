---
name: higgsfield_generation
description: Generate AI video and images with Higgsfield — the generation leg of the content system. Covers core generation, Soul ID character consistency, video explainers, product photoshoots, YouTube thumbnails, and marketplace cards. Use when a content task needs generated footage or product imagery rather than code-rendered video (that is remotion_video).
---

# Higgsfield Generation (Porter-os)

Provenance: official Higgsfield skills (github.com/higgsfield-ai/skills),
installed 2026-10-18 on Mr Porter's approval after Zero's static security
sweep — the six skills below are instruction-only (zero code files). EXCLUDED
from the install: higgsfield-brandkit (ships Python subprocess scripts; we
already own brand_guidelines), higgsfield-websites (heavy 3D pipeline scripts;
not our pipeline), and the repo's update-check.sh (an opt-in phone-home version
checker — never installed by policy).

## Sub-skills (under skills/)

- higgsfield-generate — core image/video/3D generation workflows.
- higgsfield-soul-id — persistent character identity across clips (the
  consistency feature the content pipeline was designed around).
- higgsfield-video-explainer — explainer-format generated video.
- higgsfield-product-photoshoot — product imagery for ecommerce/ads.
- higgsfield-youtube-thumbnail — thumbnail generation.
- higgsfield-marketplace-cards — product card creatives.

## Porter-os rules

- **Credits are money.** Any generation run spends Higgsfield account credits —
  $0 law: Mr Porter's approval before a generation batch, with the batch size
  and expected credit cost stated up front. No exploratory burning.
- A Higgsfield account connection does not exist yet; wiring it is a separate,
  approved step when the content system reaches stage 4.
- Likeness fence (content spec stop-list S3): never generate a real athlete's,
  creator's, or any person's likeness without confirmed rights. Soul IDs are
  built only from material we have the rights to.
- Generated footage is raw material, not a finished ad: it goes through the
  Remotion leg (assembly/render) and the Frame review loop like everything else.
