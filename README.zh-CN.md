# by-your-design

> **你才是你的设计师。** —— 先深度对齐审美，再自由探索方案，最后锁死跨端工程规范。

[English](./README.md)

**by-your-design** 是一套面向 AI Coding Agent 的**深度访谈驱动、跨端（Web · Tauri · Qt）设计 Skill**。

市面上绝大多数设计类 Skill 通常落在两个极端：
- **过于放任**：敷衍问 2–3 个宽泛问题就开始写代码，产出千篇一律的紫蓝渐变“AI 模版味”，后续改功能还顺手乱改配色和布局。
- **过于死板**：写死某一种固定风格，虽然不丑，但彻底限制了创作者的审美想象力。

**by-your-design** 把设计拆成两个刻意分离的阶段：
1. **充分发散与深度对齐（不设限）**：开场提前告知访谈节奏，通过 **4 个阶段、约 10–14 个高信息量问题**（随时可跳过或让 AI 兜底）摸清你的真实审美与反感点，给出 **2–3 套真正有差异的设计方案**，支持自由混搭直到契合你的心意。
2. **契约锁定与双端落地（不跑偏）**：把达成的共识固化为项目内的 `DESIGN.md` 与 `tokens.json`，后续编码严格按契约执行，并结合 **Web / Tauri / Qt** 各自的原生交互规范与跨风格工艺底线落地。

## 核心工作流

```text
四阶段深度访谈  ──▶  2–3 套差异化方案提案  ──▶  生成 DESIGN.md + tokens.json  ──▶  按契约严格编码
（对齐审美与场景）       （支持自由选型或混搭）          （显式确认锁定）             （Web / Tauri / Qt）
```

## 快速开始

将本仓库克隆到你的 AI Coding Agent（Claude Code、Cursor、Codex、Gemini CLI 等）的 Skills 目录中：

```bash
git clone https://github.com/zyk200536-eng/by-your-design.git
```

在项目对话中加载 `SKILL.md` 后，AI 会在编写任何界面代码前自动开启引导式设计访谈，并在你确认设计契约后再动工。

## 目录结构

```text
by-your-design/
├── SKILL.md                      # Skill 入口协议：定义「访谈→提案→锁定→编码」状态机
├── workflows/
│   ├── discovery.md              # 四阶段深度提问协议与动态追问机制
│   └── contract-lock.md          # 多方案对比、混搭收敛与 DESIGN.md/tokens 锁定规范
├── guardrails/
│   └── craft-baseline.md         # 不限风格的通用工艺底线与反“AI 味”检查清单
├── platforms/
│   ├── web.md                    # Web 端布局、响应式节奏、动效与无障碍规范
│   ├── tauri.md                  # Tauri 桌面端去网页感与原生交互规范
│   └── qt.md                     # Qt（Widgets / QSS / QML）纯代码与 Token 映射规范
├── templates/
│   ├── DESIGN.template.md        # 项目级设计契约模板
│   └── tokens.template.json      # 跨平台语义化 Design Tokens 模板
└── examples/                     # 真实项目改造与双端对比案例（持续补充中）
```

## License

[MIT](./LICENSE)
