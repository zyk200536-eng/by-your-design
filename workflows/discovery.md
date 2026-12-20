# Discovery Interview Protocol (4-Stage Deep Alignment)

The goal of discovery is **high information gain**, not speed. Generic 2–3 question prompts produce generic AI templates. Asking deeper, well-structured questions yields designs that feel unmistakably authored by the user.

## Rules of Engagement

1. **Always set expectations before Question 1**:
   > "To make sure the design truly matches your taste instead of a generic AI template, I'll walk through a 4-stage design interview (about 10–14 questions total, 3–4 per round). You can answer `"you decide"` on any question, or say `"fast mode"` if this is just a quick prototype."
2. **Never dump all stages at once**: Ask **one stage per turn** (3–4 questions). Use the user's answers from Stage N to tailor Stage N+1.
3. **Give concrete options + visual consequences**: Avoid vague open-ended prompts like "What style do you like?" Instead, offer concrete reference anchors and briefly explain the visual/interaction consequence of each choice, while always welcoming free-text answers.
4. **Prioritize exclusions**: Asking what the user *dislikes* often narrows the design space faster and more accurately than asking what they like.

## Stage 1: Context, Posture & Hierarchy
*Understand how the software lives on the user's screen.*

Ask 3–4 questions tailored to the user's request:
1. **Target platform(s)**: Web only, Tauri desktop, Qt desktop, or cross-platform (Web + Desktop)?
2. **Usage posture**: Is this an 8-hour/day workbench, a quick pop-up utility/overlay, a focused reading/writing space, or a showcase/landing experience?
3. **Primary visual hero**: When the user opens the app, what single element should command 70%+ of their attention (data/charts, canvas/editor, control panel, list/feed, or narrative copy)?
4. **Window / viewport shape** *(Desktop or hybrid)*: Persistent compact widget, floating palette, standard multi-pane desktop window, or full-screen immersive workspace?

## Stage 2: Emotional Tone, Reference Anchors & Anti-Patterns
*Establish the aesthetic compass without restricting creativity.*

Ask 3–4 questions:
1. **Aesthetic temperament**: Offer 4–5 distinct temperaments (e.g., *Precision Instrument / Industrial*, *Quiet Editorial / Paper*, *Native OS Utility*, *Tactile / Warm Craft*, *Playful / Expressive*, or user's own metaphor).
2. **Reference anchors**: Ask if there are 1–2 real apps, physical objects, hardware devices, or websites whose *feeling* (not necessarily layout) they admire.
3. **Explicit Anti-Patterns (Blacklist)**: What immediately makes a UI feel cheap or annoying to you? (e.g., purple/neon gradients, heavy glassmorphism, excessive emojis/badges, oversized rounded cards, cluttered sidebars, low-contrast gray-on-gray text).
4. **Brand / personality intensity**: Should the UI stay invisible so content shines, or carry a distinct signature personality?

## Stage 3: Spatial Structure & Visual Grammar
*Translate mood into concrete structural choices.*

Ask 3–4 questions:
1. **Information density**: Compact & high-density (see everything at once, minimal scrolling), balanced workspace, or airy & editorial (generous whitespace)?
2. **Depth & separation mechanism**: How should surfaces separate?
   - Flat tonal steps (subtle luminance shifts)
   - Crisp 1px hairline borders
   - Soft elevation shadows / layered cards
   - Tactile / beveled / physical contrast
3. **Theme & color discipline**: Dark-first, Light-first, or System-synced dual theme? Monochrome + single restrained accent, or richer multi-color semantic coding?
4. **Typography & CJK/Latin rhythm**: Geometric sans, humanist sans, neo-grotesque, editorial serif pairing, or monospace-heavy technical feel? (If bilingual Chinese/English, confirm preference for crisp system UI fonts vs. expressive web fonts.)

## Stage 4: Platform Feel & Motion Character
*Lock down the tactile details that separate amateur UIs from crafted software.*

Select 3–4 questions based on Stage 1 platforms:
- **If Web**: Navigation pattern (top bar / left rail / command palette), responsive priority (desktop-first vs. mobile-first), and scroll/storytelling rhythm.
- **If Tauri**: Window chrome (native OS titlebar vs. custom frameless titlebar with integrated tabs/search), system tray/shortcut integration, and how strictly to strip web behaviors (text selection, overscroll, browser context menu).
- **If Qt**: Pure-code Qt Widgets + QSS vs. QML? Blend closely with Windows/macOS native controls, or build a custom-styled dark/light workbench? High-DPI compactness preference.
- **Motion character (All platforms)**: Instant/zero-latency (snappy utility), subtle micro-transitions (120–180ms easing), or expressive spring physics?

## Exit Criteria
Move to **Phase 2 (Multi-Direction Proposals)** once all 4 stages are answered (or delegated via `"you decide"`). Summarize the user's taste profile in 4–5 tight bullets before presenting the proposals.
