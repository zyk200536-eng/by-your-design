# Multi-Proposal Synthesis & Contract Lock-in

Never jump from interview answers straight into code. Use proposals to let the user *see* trade-offs and refine their taste, then lock the result into a durable contract.

## Part A: Presenting 2–3 Distinct Design Proposals

Synthesize the Stage 1–4 answers into **2 or 3 genuinely different directions**. Each direction must honor the user's hard constraints and anti-patterns while exploring a distinct interpretation of their taste.

For each proposal, structure it concisely:
1. **Direction Name & One-Line Thesis** (what it feels like and why)
2. **Visual Grammar**: Surface hierarchy, color roles (with concrete hex examples), typography pairing, separation style (borders vs. luminance vs. shadow), density
3. **Layout & Platform Feel**: How it behaves specifically on Web / Tauri / Qt (chrome, navigation, shortcuts, responsive behavior)
4. **Trade-off**: What this direction optimizes for vs. what it intentionally gives up

End proposals by explicitly inviting:
- Direct selection (`"Go with Option B"`)
- **Mix-and-match** (`"Option A's density and borders + Option C's warm palette"`)
- Targeted adjustment (`"Keep Option A, but make the accent calmer"`)

## Part B: Locking the Design Contract

Once the user approves a direction (or hybrid), generate two files in the project:

1. **`DESIGN.md`** (based on `templates/DESIGN.template.md`):
   - Aesthetic thesis & reference anchors
   - Target platform rules (Web / Tauri / Qt)
   - Explicit **Anti-Patterns / Forbidden Moves** list
   - Component & state conventions
2. **`tokens.json`** (based on `templates/tokens.template.json`):
   - Platform-agnostic semantic tokens (`bg.base`, `bg.surface`, `bg.elevated`, `border.subtle`, `text.primary`, `text.secondary`, `accent.primary`, spacing scale, radii, typography scale, motion durations)

## Part C: Anti-Drift Enforcement Rules

Once `DESIGN.md` and `tokens.json` are locked:
1. **Single Source of Truth**: Every stylesheet, Tailwind config, CSS variable, QSS template, or `QPalette` mapping must derive from `tokens.json`.
2. **No Silent Style Edits**: When adding new features or fixing bugs later, do **not** introduce new colors, gradients, shadows, border radii, or fonts outside the locked contract.
3. **Explicit Amendment Protocol**: If a new feature genuinely requires a new token or layout pattern, state the proposed change, explain why the existing tokens don't cover it, and update `DESIGN.md` + `tokens.json` *after* user approval.
