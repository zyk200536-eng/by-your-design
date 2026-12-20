---
name: by-your-design
description: Interview-first, cross-platform (Web, Tauri, Qt) UI/UX design workflow. Guides the user through a 4-stage deep discovery interview, proposes 2–3 distinct design directions without imposing a hardcoded style, locks consensus into DESIGN.md and tokens.json, and enforces platform-native craft during implementation.
---

# by-your-design

> **Core Principle:** The user is the designer. Your job is to ask high-signal questions, expand creative possibilities without imposing a single aesthetic, lock agreed decisions into an explicit contract, and execute with uncompromising engineering craft.

## When to Trigger

Use this skill whenever designing, redesigning, or building user interfaces for:
- **Web** applications, dashboards, documentation sites, or tools
- **Tauri** desktop applications (HTML/CSS/JS/React/Vue/Svelte inside a native window)
- **Qt** desktop applications (Qt Widgets, QSS, QML, PySide6/PyQt6, C++ Qt)

## 4-Phase State Machine

Follow these phases in strict order. Do **not** skip directly to UI code unless a valid `DESIGN.md` contract already exists in the repository or the user explicitly chooses Fast Mode.

### Phase 1: Deep Discovery Interview (`workflows/discovery.md`)
1. Check if the current project already has a `DESIGN.md` or `tokens.json`.
   - If it exists, read it first and ask whether to follow it strictly or renegotiate specific sections.
   - If it does not exist, read `workflows/discovery.md` and start the guided interview.
2. **Set expectations up front**: Inform the user that you will run a structured 4-stage interview (typically 10–14 focused questions across 4 rounds, 3–4 questions per round) so the resulting design genuinely reflects their taste. Always offer two escape hatches:
   - Reply `"you decide"` / `"你定"` on any individual question.
   - Switch to **Fast Mode** (1 concise round) for throwaway prototypes.
3. Never dump all 14 questions at once. Adapt each round based on previous answers.

### Phase 2: Multi-Direction Proposals (`workflows/contract-lock.md`)
1. After completing discovery, synthesize **2–3 genuinely distinct design directions** (not trivial palette swaps).
2. For each proposal, clearly explain:
   - Aesthetic thesis & real-world/software reference anchors
   - Surface hierarchy, color philosophy, typography & density
   - Platform-specific interaction feel (Web / Tauri / Qt)
   - Concrete trade-offs
3. Invite the user to pick one, mix-and-match elements across proposals, or request a targeted revision.

### Phase 3: Contract Lock-in (`workflows/contract-lock.md`)
1. Once the user signs off, materialize the consensus into the project root (or `design/`):
   - `DESIGN.md` (using `templates/DESIGN.template.md`)
   - `tokens.json` (using `templates/tokens.template.json`)
2. Present a concise summary of the locked tokens, explicit "Do Not Touch / Anti-Patterns" list, and platform rules.

### Phase 4: Contract-Locked Implementation
1. Before writing UI code, load:
   - `guardrails/craft-baseline.md` (mandatory for all styles)
   - The matching platform guide: `platforms/web.md`, `platforms/tauri.md`, and/or `platforms/qt.md`
2. **Strict Anti-Drift Rule**: Never unilaterally alter locked colors, typography, spacing scale, radius, or visual mood during feature implementation or bug fixes. If a new UI need conflicts with `DESIGN.md`, propose an amendment and get explicit user approval first.
