# Web Artifacts Builder

- Use this skill for elaborate multi component web artifacts that need state management, routing, or a component library
- Do not use it for simple single file HTML or JSX artifacts, where a direct page build is faster
- The source stack is React 18 with TypeScript, Vite for development, Parcel for bundling, Tailwind CSS, and shadcn/ui components

## Process

- First, initialize a frontend project with React, TypeScript, Tailwind theming, path aliases, and a preinstalled set of shadcn/ui components
- Second, develop the artifact by editing the generated project code
- Third, bundle all code into a single self contained HTML file with JavaScript, CSS, and dependencies inlined
- Fourth, share the bundled file with the user
- Fifth, optionally test the artifact after presenting it, since testing first adds latency before the user can see anything

## Adaptation for Muse

- The source skill drives initialization and bundling through two shell scripts and a bundled archive of shadcn/ui components
- Those scripts and the archive are not bundled with this Muse skill
- In this environment, build web artifacts with the artifact tools, which handle project setup and bundling natively
- Use this skill for its planning judgment, covering when a multi component build is warranted, how to structure it, and how to keep the result shippable as one file
- The shadcn/ui component documentation lives at ui.shadcn.com

## Design guidance

- Avoid what is often called AI slop
- Avoid excessive centered layouts
- Avoid purple gradients
- Avoid uniform rounded corners on everything
- Avoid the Inter font as a default

## Source

- Adapted from the web-artifacts-builder skill in the anthropics/skills repository
- Repository: https://github.com/anthropics/skills
- License: Apache License 2.0, with full terms in LICENSE.txt in the source skill folder
- The verbatim source SKILL.md is kept in references/source-SKILL.md for provenance
