# ADR 0001: Layer Blooding on Blood's built-in `pkg/ui`

- **Status:** Accepted
- **Date:** 2026-12-29

## Context

The initial Blood Design 2.0 plan proposed defining a full custom layout engine, renderer contract, and per-platform backends (Windows, macOS, Android, Web) while verifying what Blood actually ships.

During Phase 0 reconnaissance against Blood `0.0.26`, we confirmed that the toolchain already includes:
- `pkg/ui`: retained GPU-accelerated UI toolkit (`View<Msg>`, `Box`, `Style`, `Cmds<Msg>`, `Scene`, `Window`, `FakeShell`, `OutlineText`, virtual lists, grids, canvas, animations, focus, shortcuts).
- `pkg/ui/kit`: 20+ existing widget primitives (button, switch, tabs, select, slider, dialog, drawer, toast, tooltip, skeleton, etc.).
- `pkg/ui/tokens`: pure shared tokens (`theme`, `text`, `rich_text`, `bidi`, `keys`, `pt64`, `measure`) reused by both `pkg/ui` and `pkg/tui`.
- `pkg/color`, `pkg/motion`, `pkg/svg`: pure `caps: []`, zero-FFI building blocks.
- Built-in native hosts for macOS (Metal/AppKit), Linux (wgpu/Wayland/X11), Windows (D3D12/Win32, experimental), Android (Vulkan/JNI), iOS (`ui.ios`), and Web (`ui.web`).

## Decision

Blooding will **layer on top of Blood's existing `pkg/ui`, `pkg/ui/tokens`, `pkg/color`, and `pkg/motion`** instead of building a parallel renderer contract, layout engine, or OS host layer.

- `blooding_core` remains pure (`caps: []`, zero FFI, no dependency on `ui`'s native code) so tokens, themes, style rules, and diagnostics are portable and fast to test.
- UI-facing packages (`blooding_layout`, `blooding_components`, `blooding_playground`) integrate directly with `pkg/ui` and `pkg/ui/kit`.
- Platform gaps or limits discovered in `pkg/ui` will be documented in `docs/platform-support.md` and handled with explicit fallbacks rather than silent shims.

## Consequences

- **Positive:** Dramatically smaller scope, real native GPU rendering on all Blood-supported targets, immediate access to `FakeShell` / `OutlineText` headless tests, and seamless alignment with Blood's own evolution.
- **Trade-off:** Blooding tracks Blood pre-alpha (`0.0.27`) `pkg/ui` APIs and inherits current host limits (for example, Windows marked experimental, Linux missing screen reader/Wayland IME). Keeping `blooding_core` isolated limits churn if `pkg/ui` signatures evolve.
