---
name: frontend-house-style
description: "Use for frontend implementation or visual revisions in this environment when working on landing pages, dashboards, app UIs, React or Tailwind surfaces, or component styling. This skill adds local rules on top of frontend-skill: preserve existing design systems, define CSS variable tokens, keep copy concrete, and verify desktop and mobile behavior in a real browser before claiming polish."
---

# Frontend House Style

This is a local add-on to `frontend-skill`, not a replacement. Use both when the task is visual frontend work and quality depends on layout, hierarchy, copy restraint, motion, and browser verification.

## Workflow

1. Classify the surface:
- marketing or landing page
- product or dashboard or admin surface
- component or interaction polish

2. Read the existing UI before changing it.
- Preserve an established design system, component library, spacing rhythm, and information architecture.
- If the current UI is weak, improve only the parts touched by the task unless the user explicitly asks for a redesign.

3. Before editing, write a short preflight in your notes:
- surface type
- visual thesis
- content plan
- interaction thesis
- constraints

If the task is small, one line per item is enough.

4. Build with repo-safe defaults.
- Prefer the project's existing stack first.
- If the repo gives no strong direction, React plus Tailwind is the default.
- Put design tokens in CSS variables before scattering raw values through JSX.
- Define at minimum: `--color-bg`, `--color-surface`, `--color-text`, `--color-muted`, `--color-accent`, `--radius`, `--shadow`, and a type scale or font roles.
- Keep to one accent color unless the existing product already uses more.
- Use real copy, real labels, and domain language. Avoid placeholder marketing filler.

5. Match the surface type.
- Landing pages: hero first, one dominant visual anchor, sparse copy, clear CTA, full bleed when appropriate.
- Product UI: start with the working surface, not a hero. Prioritize orientation, filtering, status, tables, charts, and decision support.
- Components: improve hierarchy, affordance, states, and spacing before adding decoration.

6. Motion rules.
- Add motion only when it improves hierarchy, state change, or affordance.
- For visually led work, ship 2-3 intentional motions max.
- Keep motion fast, restrained, and smooth on mobile.
- Remove ornamental animation.

## Hard Rules

- No generic SaaS card grids as the default answer.
- No hero cards unless the interaction truly requires them.
- No purple-on-white defaults.
- No multiple accent colors without a system reason.
- No dense shadow stacks as a substitute for hierarchy.
- No placeholder copy that sounds like prompt text.
- No unverified claims that a page is responsive or polished.

## Browser Verification

Do not consider frontend work complete until you verify it in a browser.

Minimum loop:

1. Run the app.
2. Check desktop width.
3. Check mobile width.
4. Capture a screenshot or browser artifact.
5. Check console errors.
6. Fix overlaps, overflow, clipped text, broken focus states, and contrast issues.

Preferred tools in this environment:

- `playwright` for browser automation and screenshots
- `screenshot` for quick visual capture
- browser or devtools MCP tools when they are already part of the workflow

If verification cannot be run, say that explicitly in the final response.

## Prompting Hints

When the harness supports it:

- Use low or medium reasoning for straightforward frontend tasks.
- Ground the model with actual product context, copy, screenshots, or Figma references.
- If the user provides a Figma link, use the Figma implementation workflow instead of approximating by eye.

## Litmus Checks

- Is the first screen unmistakably about the right product or task?
- Can the UI be understood by scanning headings and primary actions?
- Are cards actually necessary?
- Did tokens and typography stay coherent across the page?
- Does the layout survive common desktop and mobile widths?
- Did the browser check pass without console errors or visual collisions?
