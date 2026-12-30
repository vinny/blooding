# Platform Support & Capability Matrix

This matrix reflects the **real capabilities shipped in Blood `0.0.27`** (`pkg/ui` and sibling packages), verified directly against the local toolchain. No backend is marked as supported by Blooding until it has been built and tested with Blooding components.

## Underlying Blood `0.0.27` Backends

| Target | Blood Package | Native Rendering & Host | Text & Shaping | Accessibility | Current Blood Limits |
|---|---|---|---|---|---|
| **macOS** | `ui` | AppKit + Metal + CoreGraphics + CoreVideo + IOSurface | CoreText | `a11y_mac.m` | Requires Xcode CLT 16.3+. `frost` style is macOS-only (max 8 nodes, needs `overlay: true`). |
| **Linux** | `ui` | Wayland / X11 + `wgpu-native` v29 (Vulkan) | FreeType + HarfBuzz + Fontconfig | `a11y_linux.c` (partial) | No screen reader support, no Wayland IME, no horizontal scrolling, non-antialiased triangle edges. Headless tests work without dev libs. |
| **Windows** | `ui` | Win32 + DirectComposition + Direct3D 12 | DirectWrite + IMM32 | `uia_win.c` (UIA) | Marked **experimental** in Blood `pkg/ui`. No notifications or stored credentials in `ui.desktop`. |
| **Android** | `ui.android` | `ANativeActivity` / `BloodView` + Vulkan 1.1 (`libvulkan.so`) | JNI `android.graphics.{Paint,Typeface,Bitmap,Canvas}` + R8/RGBA8 shelf atlas | `access.blood` | API 28+ (compile SDK 34+). Icons use Unicode fallbacks unless rendered through `blood_iconify_ui` / image uploads. Image store capped at 1,024 RGBA8 uploads / 16 MiB. |
| **iOS** | `ui.ios` | `ui.ios.Surface<Msg>` | Host bridge | Platform bridge | Not yet verified in this workspace. |
| **Web (WASM)** | `ui.web` | 12-plane zero-import frame snapshot + JS host bridge (`js/render.js`, `js/window.js`) | DOM editor bridge (`js/editor.js`) | Accessibility projection | Browser JS runtime required to host the WASM module. Not yet verified in this workspace. |
| **Terminal** | `tui` / `terminal` | Cell-based terminal UI (zero C, no GPU) | Cell width / `ui.tokens` | Text-based | Shares `ui.tokens` only; not a pixel-based `pkg/ui` backend. |

## Pure Shared Blood Packages (`caps: []`, zero FFI)

| Package | Role in Blooding |
|---|---|
| `color` | Linear RGB/RGBA, transfer functions, Oklab, `ColorSpace` conversions. |
| `motion` | Closed-form springs, designer spring tokens, easing curves, combinators. |
| `ui.tokens` | Shared themes, key defs, bidi, rich text, text measurement primitives. |
| `svg` | Pure SVG 1.1 parser and RGBA8 CPU rasterizer (already used by `blood_iconify_ui`). |

## Blooding Verification Status

Tested against Blood `0.0.27` in headless unit-test mode (`ui.Scene`, `ui.FakeShell`, `ui.OutlineText`) and verified on Windows headless GPU rendering (`blood build packages/playground` + `--headless-render`, D3D12 + DirectWrite). Additional platform targets will be recorded here as they are verified.
