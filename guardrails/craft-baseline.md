# Universal Craft Baseline (Style-Agnostic Guardrails)

These rules **never dictate an aesthetic style**. Whether the user chooses brutalist, warm paper, ultra-minimal dark, retro hardware, or expressive color, every shipped interface must pass these engineering craft baselines.

## 1. Visual Hierarchy & Legibility
- **Contrast floor**: Primary body text meets WCAG AA (`>= 4.5:1` normal text, `>= 3:1` large text and critical icons/borders). Never hide readable labels in ultra-low-contrast gray.
- **3-level hierarchy cap**: Within any single panel or card, limit typographic/visual emphasis to at most 3 levels (Primary title/value → Secondary label/metadata → Tertiary hint).
- **Tabular numbers**: Always use `font-variant-numeric: tabular-nums` (or monospace figures in Qt/CSS) for counters, prices, timestamps, metrics, and tables so digits align cleanly and never jitter during live updates.
- **CJK + Latin harmony**: Ensure balanced line-height (`1.5–1.7` for Chinese body copy, `1.2–1.35` for headings) and avoid italicizing Chinese characters.

## 2. Spatial Discipline
- **Consistent spacing scale**: Use a single base unit (typically `4px` or `8px`) across padding, gaps, and margins. Never use arbitrary magic numbers like `13px` or `22px` without a documented reason.
- **Alignment & optical balance**: Align baselines and edges across adjacent controls. Icons paired with text must be optically centered and scaled proportionally (`1.1x–1.25x` of text size).
- **Concentric radii**: When nesting rounded containers, calculate `innerRadius = max(0, outerRadius - padding)` so nested corners look intentional rather than pinched.

## 3. Complete Interactive States
Every interactive element (button, input, list row, tab, toggle, menu item) must explicitly define all applicable states:
1. `default`
2. `hover`
3. `active` / `pressed`
4. `focus-visible` (clear keyboard focus indicator)
5. `disabled` (reduced contrast + non-interactive cursor)
6. `loading` / `empty` / `error` (for data views and forms)

## 4. Anti-"AI Slop" Checklist
Unless the user *explicitly* requested one of these in Discovery, **never** default to:
- Generic purple/indigo-to-cyan gradients on dark backgrounds
- Heavy neon outer glows or excessive backdrop-blur glassmorphism
- Decorative emojis injected into every heading, button, or list item
- Unrequested marketing hero banners inside productivity tools or dashboards
- Nested cards-inside-cards-inside-cards with heavy drop shadows
- Fake placeholder metrics or Lorem Ipsum when real/empty states should be shown
