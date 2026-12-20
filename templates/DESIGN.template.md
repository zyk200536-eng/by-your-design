# DESIGN.md — Project Design Contract

> Locked via `by-your-design`. All UI implementation and future edits must follow this contract. To change the aesthetic direction, explicitly renegotiate and update this file first.

## 1. Aesthetic Thesis
- **Project**: `<Project Name>`
- **Target Platform(s)**: `Web` / `Tauri` / `Qt`
- **Chosen Direction**: `<Direction Name & 1–2 sentence thesis>`
- **Reference Anchors**: `<1–2 concrete apps, objects, or design idioms>`

## 2. Explicit Anti-Patterns (Forbidden)
- `<e.g., No purple/neon gradients>`
- `<e.g., No decorative emojis in UI chrome>`
- `<e.g., No nested card-in-card shadows>`

## 3. Spatial & Visual Grammar
- **Density**: `<Compact / Balanced / Airy>`
- **Surface Separation**: `<Tonal luminance steps / 1px hairline borders / Soft elevation>`
- **Theme Strategy**: `<Dark-first / Light-first / Dual system-synced>`
- **Typography**:
  - Sans / UI: `<Font stack>`
  - Monospace / Data: `<Font stack>`
  - Numeric alignment: `tabular-nums`
- **Motion Character**: `<Instant / Subtle 120–180ms / Expressive>`

## 4. Platform-Specific Rules
- **Window / Viewport**: `<Titlebar, drag region, breakpoints, DPI notes>`
- **Navigation & Shortcuts**: `<Primary nav pattern, keyboard shortcuts>`
- **Component Conventions**: `<Buttons, inputs, lists, dialogs, empty/error states>`

## 5. Token Source
All concrete colors, spacing, radii, and type sizes are defined in [`tokens.json`](./tokens.json).
