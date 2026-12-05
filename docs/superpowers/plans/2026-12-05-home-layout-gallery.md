# Compact Homepage and Responsive Gallery Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Reduce the homepage's vertical and horizontal footprint, keep gallery photos visible on mobile, and link Julia Gabrielly's profile to her website.

**Architecture:** Keep the existing static HTML/CSS structure and adjust the shared section and hero sizing in `style.css`. Reuse the existing professional-card button styling in `index.html`; no JavaScript, dependencies, or gallery viewer are needed.

**Tech Stack:** HTML, CSS, static files; validate with the integrated browser at desktop and mobile viewport sizes.

---

## Files and responsibilities

- Modify `style.css` for shared section width/spacing, hero height, and the gallery's mobile grid.
- Modify `index.html` for Julia's external site link.

### Task 1: Compact the layout and repair mobile gallery sizing

**Files:**
- Modify: `style.css`

- [x] **Step 1: Reduce shared widths, section spacing, and hero height**

Update the shared section rule to:

```css
section {
  padding: 2rem 1.5rem;
  margin: 0 auto;
  max-width: 1400px;
}
```

In `.home`, set `min-height: 52vh`. For `.sobre`, `.galeria`, `.servicos`, `.profissionais`, `.endereco`, and `.horarios`, replace `padding-top: 36px` with `padding-top: 2rem`.

- [x] **Step 2: Make the compact dimensions consistent at mobile breakpoints**

Inside `@media (max-width: 768px)`, set the shared section padding to `1.6rem 1.2rem`, set those six content sections' `padding-top` to `1.6rem`, and change the existing `.home` `min-height` from `70vh` to `48vh`. Remove the `.home` `min-height: 55vh` override from the existing 480px media query. Add this mobile gallery rule:

```css
.galeria__row {
  grid-template-columns: minmax(0, 1fr);
}
```

Keep the existing two-column gallery grid through 768px and its one-column override below 420px. The highlight image's existing mobile `3 / 4` aspect ratio remains in effect.

- [x] **Step 3: Check whitespace and inspect both responsive layouts**

Run:

```powershell
git diff --check
```

Expected: no whitespace errors. Open `index.html` in the integrated browser and inspect at 1440×900 and 390×844. Expected: the desktop hero is about half the viewport height; mobile shows the highlight below the photo grid; gallery images use the available width with no horizontal scrolling.

### Task 2: Link Julia's professional card to her website

**Files:**
- Modify: `index.html`

- [x] **Step 1: Add a link after Julia's description**

Inside Julia Gabrielly's `<article class="profissionais__item">`, immediately after the `.profissionais__text` paragraph, add:

```html
<a class="profissionais__btn" href="https://studiojuliagabrielly.com.br/" target="_blank"
  rel="noopener noreferrer">Visitar site</a>
```

- [x] **Step 2: Verify the link and final diff**

Inspect the rendered professional card and confirm the “Visitar site” button appears and points to the exact URL. Confirm `target="_blank"` is paired with `rel="noopener noreferrer"`, then run:

```powershell
git diff --check
```

Expected: no whitespace errors; only the planned files and requested changes are present.
