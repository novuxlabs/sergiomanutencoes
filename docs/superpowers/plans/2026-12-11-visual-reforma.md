# Sergio Reparos Visual Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the Sergio Reparos landing page more compelling and easy to contact from desktop, tablet, and mobile.

**Architecture:** Keep the existing standalone Angular component and local image assets. Reshape the current page markup and implement its visual system and responsive breakpoints in component/global styles without adding dependencies.

**Tech Stack:** Angular 18 standalone component, HTML template, SCSS.

**Spec:** `docs/superpowers/specs/2026-12-11-visual-reforma-design.md`

## Global Constraints

- Keep yellow and blue as the main brand colors.
- Preserve current service names, Portuguese copy, existing images, and footer credit.
- Do not invent phone numbers, prices, testimonials, or other business details.
- Support desktop, tablet, and mobile layouts without horizontal overflow.
- Use existing Angular and assets; add no dependencies.

## Review Focus

- Mobile layouts: hero and service cards stack cleanly and keep the contact action easy to reach.
- Tablet widths: grid and image proportions adapt without squeezed text.
- Missing WhatsApp number: do not ship a fabricated wa.me destination.
- Existing assets: preserve image paths and accessible descriptions.
- Keyboard access: CTA and links remain focusable with visible focus states.

---

### Task 1: Refresh landing page structure and responsive styling

**Files:**
- Modify: `src/app/app.component.html`
- Modify: `src/app/app.component.scss`
- Modify: `src/styles.scss`
- Modify: `src/index.html`
- Modify: `angular.json` (raise the component style budget to accommodate the responsive visual system)

**Interfaces:** Existing `AppComponent` standalone template and public image assets; no new component or dependency.

- [x] Replace the sparse markup with a responsive header, hero with clear maintenance value proposition and contact CTA, services grid using the six existing service assets, and preserved footer credit.
- [x] Keep all visible copy in Portuguese; no WhatsApp number was present, so the contact CTA points to the services section.
- [x] Build the yellow/blue visual system with consistent typography, spacing, card treatments, hover/focus states, and image sizing.
- [x] Add responsive behavior for mobile (up to 640px), tablet (641–1024px), and desktop (above 1024px).
- [x] Set the document language to Brazilian Portuguese and add a concise search description in `src/index.html`.
- [x] Check the changed HTML/CSS against the spec and inspect the diff for missing sections, broken asset paths, or horizontal overflow rules.
- [x] Confirm production build and inspect desktop, tablet, and mobile layouts in the browser preview.
