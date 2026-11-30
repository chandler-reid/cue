# ADR-008: UI Technology Stack

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team

## Context

The plugin requires a modern UI for both HUD and Manager windows. Requirements:

- Cross-platform (macOS, Windows, Linux)
- Fast rendering (60fps or 30fps acceptable)
- Small bundle size
- Easy to develop/maintain
- Integration with C++ iPlug2 core

## Decision

Use **Native WebViews + Preact** for UI.

### Stack

**Frontend:**

- **Preact** (3KB React alternative)
- **TailwindCSS** (utility-first CSS, only core classes)
- **Markdown renderer** (marked.js)

**WebView Integration:**

- **macOS**: WKWebView (WebKit)
- **Windows**: WebView2 (Edge Chromium)
- **Linux**: WebKitGTK

**C++ ↔ JavaScript Bridge:**

- Message passing via `postMessage` API
- JSON serialization with nlohmann/json

### Rationale

**Why WebView?**

- ✅ Modern HTML/CSS/JS for rapid UI development
- ✅ Cross-platform with native performance
- ✅ Confirmed to work with iPlug2 (user verified)
- ✅ No Electron overhead (use system webview)

**Why Preact over React?**

- ✅ Smaller (3KB vs 40KB)
- ✅ Same API as React
- ✅ Better for plugin size constraints

**Why not pure C++ UI (iGraphics)?**

- Complex modern UI easier in web tech
- Webview gives us markdown rendering, flexbox, etc.

### Alternatives Considered

- **iPlug2 iGraphics (SKIA)**: Too low-level for complex UI
- **Dear ImGui**: Good for debug UIs, not polished product
- **Qt/QML**: Large dependency, licensing concerns
- **Electron**: Too heavy for a plugin

## Consequences

**Positive:**

- Rapid UI development
- Modern UX (animations, transitions)
- Easy styling with Tailwind
- Markdown support built-in

**Negative:**

- WebView memory overhead (~30-50MB per window)
- Platform-specific webview bugs
- Message passing adds latency (acceptable for UI)

## Critical Restrictions

**NEVER use localStorage or sessionStorage** - not supported in Claude.ai artifact environment. Always use:

- React state (`useState`, `useReducer`) for UI state
- Message passing to C++ for persistent data

## References

- [Architecture Document - Section 10](../architecture/note-plugin-arch-v1.md#10-ui-architecture-webview--preact)
