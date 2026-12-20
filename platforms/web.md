# Platform Guide: Web

Use this guide alongside `DESIGN.md` and `guardrails/craft-baseline.md` when implementing Web interfaces (vanilla HTML/CSS/JS, React, Vue, Svelte, Tailwind, etc.).

## 1. Token Mapping
- Expose all locked values from `tokens.json` as CSS Custom Properties on `:root` (and `[data-theme="light"]` / `[data-theme="dark"]` if dual-theme).
- Never scatter raw hex codes across components; reference semantic tokens (`var(--bg-surface)`, `var(--text-primary)`, `var(--border-subtle)`).

## 2. Layout & Responsive Rhythm
- Design explicit breakpoints aligned with the user's Stage 4 priority (desktop-first workbench vs. mobile-first web app).
- Keep reading line length comfortable (`55–75ch` for prose; full-width fluid grid for data tables and workspaces).
- Prevent horizontal overflow at all supported viewports; handle long strings with intentional `truncate` / `line-clamp` + tooltips rather than broken wrapping.

## 3. Navigation, URL & Feedback
- Reflect major views, tabs, and filter states in URL/history where appropriate so Back/Forward and reload behave predictably.
- Provide immediate visual feedback for async actions (optimistic UI, inline spinners, subtle toasts) without jarring full-page layout shifts (CLS).

## 4. Accessibility & Motion
- Use semantic HTML (`<button>`, `<nav>`, `<main>`, `<dialog>`) instead of clickable `<div>`s.
- Preserve clear `:focus-visible` rings for keyboard navigation.
- Respect `@media (prefers-reduced-motion: reduce)` by disabling non-essential transforms/animations.
