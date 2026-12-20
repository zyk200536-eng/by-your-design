# Platform Guide: Tauri Desktop

A Tauri app runs web tech inside a native window—the #1 failure mode is feeling like a **website trapped in a desktop frame**. Use this guide to deliver authentic native desktop ergonomics.

## 1. Window Chrome & Framing
- **Custom titlebar (when chosen)**: Reserve a clean drag region (`data-tauri-drag-region`) while explicitly excluding interactive buttons/inputs inside the header from dragging.
- **OS-aware window controls**: Match platform conventions (right-aligned minimize/maximize/close on Windows/Linux; traffic-light inset padding on macOS).
- **Root viewport lock**: Lock `html, body` to `height: 100vh; overflow: hidden` for workbench apps so scrolling happens only inside dedicated panes—never let the whole window rubber-band or show awkward outer scrollbars.

## 2. De-Webification Essentials
- **Text selection**: Set `user-select: none` on chrome, sidebars, toolbars, buttons, and icons; explicitly re-enable `user-select: text` only on inputs, code blocks, logs, and readable content areas.
- **Context menus**: Disable the default browser right-click menu ("Inspect Element", "Reload") in production builds and replace it with contextual native or custom app menus where useful.
- **Drag & drop / links**: Prevent accidental file-drop navigation; open external `https://` links via Tauri's shell/opener plugin rather than hijacking the app WebView.
- **Scrollbars**: Style scrollbars to be thin, unobtrusive, and theme-matched (or overlay-style) rather than chunky default browser bars.

## 3. Desktop Ergonomics & State
- **Keyboard-first affordances**: Support standard desktop shortcuts (`Ctrl/Cmd+K` command palette, `Ctrl/Cmd+,` settings, `Esc` to dismiss modals/popovers, arrow keys in lists) and surface shortcut hints cleanly.
- **Window state & theme sync**: Persist window size/position where appropriate and sync cleanly with OS dark/light mode changes without white flash on startup (set initial window background color in `tauri.conf.json` to match `bg.base`).
- **Compact density**: Desktop users sit closer to larger screens—avoid oversized mobile padding (`p-8` everywhere) or giant marketing fonts (`text-5xl`) inside utility windows.
