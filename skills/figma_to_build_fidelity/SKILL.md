# Figma to Build Fidelity

## Build the yardstick before building

- Export full frame renders at every designed width before writing code, and name the exact frame and version the build must match.

- Derive a written visual spec from the frames themselves, covering page background, section order, section heights, spacing, type, colors and image placement.

- Take colors, sizes and spacing from the frame data, never from a prior build, a memory of the design or a builder guess, because a wrong token carried forward reproduces the wrong design faithfully.

- Match every design image to its placement in the frame and list the real artwork the design uses, including logo files, before the build starts.

## Build from the yardstick

- Use the design own assets for logos, photos and graphics, and never substitute styled text, stock images or code drawn stand ins for artwork the frame carries.

- Build section by section against the spec measurements at each designed width, and record any width the frame does not cover as an interpolation the user has not approved.

- Keep functional rules such as links, prices and checkout paths in a separate checklist from the visual spec, so a design pass never rewrites working behavior and a functional pass never loosens the design.

- Stop and report when a frame, an asset or a measurement cannot be read, rather than approximating that section and presenting the result as a copy.

## Compare the render and fix in one list

- Render the built page and place screenshots beside the frame exports section by section at desktop and mobile widths before the user sees a preview.

- Check sizing, spacing, imagery, colors, type and section order against the spec on the full page at real display size, not only the sections that changed.

- Collect every mismatch into one consolidated fix list and send that list back to the builder once, instead of handing the user a preview and letting their corrections become the fix list.

- Repeat the render and compare pass after fixes until no mismatch remains, or name the remaining mismatch plainly in the delivery.

## Present only a checked preview

- Treat code checks for links, prices and section presence as a separate claim from design verification, and never present code complete as design complete.

- Withhold the preview when the render check could not run, and say the build is unverified and what blocks the check, rather than handing it over anyway.

- State in the delivery which widths passed the comparison, which assets were matched to the frame and any intentional deviation from the frame with its reason.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer building a local replica that can be screenshotted freely and porting it to the target surface after it passes, when the target surface cannot render a draft for comparison.

- Prefer assigning the rebuild to the seat that authored the winning design when that seat exists, while the orchestrator keeps ownership of the comparison pass itself.
