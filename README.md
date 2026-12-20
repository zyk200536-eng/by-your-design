# by-your-design

> **You are your own designer.** — Interview first, explore freely, lock the craft.

[简体中文](./README.zh-CN.md)

**by-your-design** is an interview-first, cross-platform (**Web · Tauri · Qt**) design skill for AI coding agents.

Most AI design prompts fail at one of two extremes:
- **Too loose**: The agent asks 2 generic questions and outputs generic purple-gradient "AI slop" while silently mutating styles on every follow-up edit.
- **Too rigid**: A single hardcoded aesthetic template forces every app to look identical and boxes in your creativity.

**by-your-design** splits design into two deliberate phases:
1. **Diverge freely with depth**: Set expectations up front, run a 4-stage guided interview (10–14 high-signal questions with escape hatches), explore 2–3 genuinely distinct design proposals, and mix-and-match until it matches *your* vision.
2. **Lock the contract, guard the craft**: Freeze the agreed decisions into `DESIGN.md` and `tokens.json`, then enforce platform-native execution across **Web**, **Tauri**, and **Qt** under style-agnostic engineering guardrails.

## Workflow

```text
Stage 1–4 Deep Interview  ──▶  2–3 Distinct Proposals  ──▶  DESIGN.md + tokens.json  ──▶  Contract-Locked Coding
  (Discovery & Taste)            (Choose / Mix-and-Match)       (Explicit Sign-off)         (Web / Tauri / Qt)
```

## Quick Start

Clone or copy this skill into your AI coding agent's skills directory (Claude Code, Cursor, Codex, Gemini CLI, etc.):

```bash
git clone https://github.com/zyk200536-eng/by-your-design.git
```

Then point your agent to `SKILL.md` (or install it into `.claude/skills/by-your-design` / `.agents/skills/by-your-design`) and start a new UI task. The agent will automatically launch the guided design interview before writing any UI code.

## Repository Structure

```text
by-your-design/
├── SKILL.md                      # Agent entrypoint & 4-phase state machine
├── workflows/
│   ├── discovery.md              # 4-stage deep interview protocol & escape hatches
│   └── contract-lock.md          # Multi-proposal synthesis & DESIGN.md/tokens locking
├── guardrails/
│   └── craft-baseline.md         # Style-agnostic craft baseline & anti-AI-slop rules
├── platforms/
│   ├── web.md                    # Web layout, responsive rhythm, motion & a11y
│   ├── tauri.md                  # Tauri desktop de-webification & native feel
│   └── qt.md                     # Pure-code Qt Widgets / QSS / QML token mapping
├── templates/
│   ├── DESIGN.template.md        # Project-level design contract template
│   └── tokens.template.json      # Cross-platform semantic token schema
└── examples/                     # Before/after showcases (coming soon)
```

## License

[MIT](./LICENSE)
