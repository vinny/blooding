# Architecture

Blooding is a native-first design system layered directly on top of Blood `0.0.27`'s built-in UI and pure math/graphics packages.

## Layering

```text
Blood Application
       |
blooding_playground / consumer app
       |
+--------------------+---------------------+
| blooding_components | blooding_themes    |
| (over ui / ui.kit)  | (Light / Dark / …) |
+--------------------+---------------------+
       |
blooding_layout (typed composition helpers over ui.Box)
       |
blooding_core (pure, caps: [], zero FFI)
  - primitive, semantic, and component tokens
  - color, spacing, sizing, typography, radius, border, elevation, motion
  - theme resolution, inheritance, and diagnostics
  - accessibility metadata contracts
       |
+--------------------+---------------------+
| Optional:          | Blood Built-ins:    |
| blooding_iconify   | pkg/ui, ui.tokens,  |
| -> blood_iconify_ui| pkg/color, motion   |
+--------------------+---------------------+
       |
Blood Native Backends (macOS, Linux, Windows, Android, iOS, Web)
```

## Key Boundaries

1. **Pure core (`blooding_core`):**
   - Must stay `caps: []` with zero FFI and zero GPU/OS dependencies.
   - Safe for headless unit tests, WASM builds, and future `tui` integrations.
   - Uses semantic tokens rather than hardcoded brand hex values.
2. **Reuse Blood's native runtime:**
   - Layout, hit testing, focus, retained tree, GPU shaders, text shaping, and OS accessibility hooks are provided by `pkg/ui` and its platform packages.
   - Blooding adds design tokens, coherent theming, typed composition ergonomics, component specs, accessibility verification, and the Playground.
3. **Optional icon integration (`blooding_iconify`):**
   - Consumes `blood_iconify` / `blood_iconify_ui` as an optional adapter.
   - Never duplicates IconifyJSON parsing, alias resolution, transforms, catalog metadata, or raster caching.
4. **No empty backend placeholders:**
   - Only add workspace members and directories when they contain real code and tests.

## Brand Token Baseline

From the Blooding Brand Book v1.0:
- Brand colors: Blood Coral `#F05A67`, Obsidian `#151820`, Cloud `#E7EAF0`, Iris `#7887F5`, Mint `#40BFA5`, Slate `#78808F`, Coral Action `#B83248`.
- First-class modes: **Light** and **Dark** (plus future **High Contrast**).
- Note on Blood `ui.Color`: Blood stores linear RGBA internally and blends in encoded sRGB via `Color.over_srgb` / `Color.mix_srgb`. Hex-to-linear conversion must be consistent and tested.
