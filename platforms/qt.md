# Platform Guide: Qt Desktop (Widgets / QSS / QML)

Use this guide when building pure-code Qt desktop interfaces (C++ Qt, PySide6, PyQt6, Qt Widgets + QSS, or QML) so the UI feels crisp, native, and maintainable.

## 1. Token Mapping (`tokens.json` → Qt)
- Centralize all locked tokens from `tokens.json` in a single theme module (e.g., `theme/tokens.py` or `theme/Tokens.h`) that generates both `QPalette` and parameterized QSS stylesheets (or QML `QtObject` singletons).
- Never hardcode hex colors or pixel sizes inside individual widget constructors.
- Separate **structural geometry** (layouts, margins, spacing via `QLayout::setContentsMargins` / `setSpacing`) from **visual skin** (colors, borders, radii via QSS / custom `paintEvent`).

## 2. High-DPI & Sharpness
- Rely on Qt's logical pixel scaling (`AA_EnableHighDpiScaling` / Qt6 automatic DPI scaling); avoid fixed pixel sizes on text-containing widgets (`setFixedWidth` / `setFixedHeight` causes clipping across 125%/150%/200% Windows scaling). Prefer `setMinimumWidth`, `QSizePolicy`, and font-metric-derived dimensions.
- Use SVG icons rendered at `devicePixelRatio` (not blurry raster PNGs) and recolor monochrome icons dynamically from `text.secondary` / `text.primary` / `accent.primary`.

## 3. Native Ergonomics & QSS Pitfalls
- **Focus & hover states**: Define explicit `:hover`, `:pressed`, `:focus`, `:disabled`, and `:checked` rules in QSS; never strip focus indicators without providing a clean custom focus border (`border: 1px solid <accent>`).
- **QSS inheritance quirks**: Remember that setting a `background-color` or `border` on a `QPushButton` or `QComboBox` overrides the OS native painter—once styled via QSS, define *all* sub-controls (`::drop-down`, `::down-arrow`, `QAbstractItemView`, `QScrollBar::handle`) so half-styled native artifacts never leak through.
- **Clean scrollbars & splitters**: Style `QScrollBar` to be slim and frameless, and give `QSplitter::handle` a subtle hover highlight so resizable panes feel tactile.
- **Zero-flicker updates**: Batch dynamic list/table updates (`setUpdatesEnabled(false)` during bulk inserts) and keep animations lightweight (`QPropertyAnimation` at 120–180ms with `QEasingCurve::OutCubic`) so the UI stays snappy even on modest hardware.

## 4. Windows / OS Conventions
- Respect OS button ordering in dialogs (e.g., `[Primary] [Cancel]` on Windows; use `QDialogButtonBox` where appropriate).
- Provide keyboard mnemonics, `Tab` order, and `Esc` / `Enter` dialog semantics out of the box.
- Set the window background and native dark titlebar attribute (e.g., DWMWA_USE_IMMERSIVE_DARK_MODE on Windows 11 for dark themes) before `show()` to prevent startup white flashes.
