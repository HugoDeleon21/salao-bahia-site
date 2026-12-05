# Design: compact homepage and responsive gallery

## Goal

Reduce the homepage's vertical footprint and side margins, fix gallery sizing on mobile, and add a direct link to Julia Gabrielly's website.

## Decisions

- Use the more compact direction selected in the visual preview.
- Set the hero to 52vh on desktop and 48vh on mobile.
- Increase the shared section content width from 1,200px to 1,400px. Use `2rem 1.5rem` section padding on desktop and `1.6rem 1.2rem` on mobile, with the individual content sections following the same reduced top spacing.
- At widths up to 768px, stack the gallery highlights under the photo grid instead of keeping the desktop 300px highlights column. Keep two photo columns where there is room and one below 420px.
- Add a “Visitar site” link to Julia's card for `https://studiojuliagabrielly.com.br/`, opening in a new tab with `rel="noopener noreferrer"`.

## Scope and implementation

Changes are limited to `style.css` and `index.html`. The gallery's desktop grid remains intact; its mobile layout becomes a single-column parent with a responsive photo grid, so no image is squeezed into a narrow leftover column. The existing card styles will be reused for Julia's link. No modal, image viewer, new dependency, or unrelated content changes are included.

## Validation

- Inspect the page in a desktop viewport and a narrow mobile viewport (around 390px).
- Confirm the mobile gallery stacks its highlight below the grid and that its images remain visible without horizontal overflow.
- Confirm the reduced hero and section spacing, and verify Julia's link URL and new-tab security attributes.
