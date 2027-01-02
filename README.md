<div align="center">

<h1>
  <img src="logo/blooding-symbol.svg" alt="Blooding symbol" width="36" height="36" valign="middle" />
  &nbsp;blooding
</h1>

*Shape interfaces. Build natively.*

A native-first design system for [Blood](https://github.com/anomalyco/blood).

[![Blood Tests](https://github.com/vinny/blooding/actions/workflows/blood-tests.yml/badge.svg)](https://github.com/vinny/blooding/actions/workflows/blood-tests.yml)
[![Live Demo](https://img.shields.io/badge/demo-live%20site-F05A67)](https://vinny.github.io/blooding/)
[![Listed on blood.so](.github/badges/blood-so.svg)](https://blood.so/project/vinny--blooding/?utm_source=github&utm_medium=badge)
[![BloodPkg](https://bloodpkg.org/badge/vinny/blooding.svg)](https://bloodpkg.org/pkg/vinny/blooding/)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/vinny1)

[Explore the live demo site](https://vinny.github.io/blooding/)

</div>

---

![Blooding Playground transitioning between Dark and Light themes](docs/assets/playground-preview.webp)

*Rendered natively by `blooding_playground` using Blood `0.0.30` (`D3D12` + `DirectWrite`). Static captures: [Dark](docs/assets/playground-dark.png) | [Light](docs/assets/playground-light.png).*

## Overview

**Blooding** is a native-first design system for building consistent, accessible, and expressive interfaces in Blood. It layers design tokens, themes, typed composition utilities, components, contrast diagnostics, and an interactive playground directly on top of Blood's built-in native UI stack (`pkg/ui`, `pkg/ui/tokens`, `pkg/color`, and `pkg/motion`).

Blooding takes conceptual inspiration from three established systems:

- **Tailwind CSS** - typed composition utilities (`s_bg`, `s_pad`, `s_rounded`, `s_border`, `s_shadow`, `s_text`, `b_row`, `b_gap`) mapped to semantic tokens instead of CSS strings.
- **Bootstrap** - predictable component organization, sizes, and variants (`button`, `card`, `badge`, `alert`, `checkbox`, `switch`, `text_field`, `tabs`, `segmented_control`, `button_group`, `list_item`, `breadcrumbs`, `avatar`, `progress`, `skeleton`, `accordion`, `toast`, `dialog`).
- **Fluent 2** - optional inspired light/dark theme presets alongside Blooding's own visual identity.

Blooding is an independent project with **no affiliation** to Tailwind Labs, Bootstrap, or Microsoft. It does not parse CSS, render HTML, or rely on a WebView.

## Requirements

- **Blood `0.0.30`** (pre-alpha). APIs may change across compiler releases.
- Platform build requirements depend on the target backend (see [docs/platform-support.md](docs/platform-support.md)).

## Using as a Blood dependency

### Recommended: single GUI dependency (`blooding_ui`)

For GUI apps, add `blooding_ui` once in your `package.blood` (it pulls `blooding_core` automatically and exposes tokens, themes, utilities, and all components):

```blood
Package {
    name: "my_app"
    entry: "my_app.main"
    caps: []
    deps: [
        Dep {
            name: "blooding_ui"
            source: .Git { url: "https://github.com/vinny/blooding", subdir: "packages/ui" }
            allow_ffi: true
            allow_callbacks: ["blood_ui_live_relayout_cb"]
        },
    ]
}
```

Then lock and fetch dependencies:

```sh
blood pkg lock
blood pkg fetch
```

### Pure tokens and themes only (`blooding_core`)

If you only need colors, scales, themes, and WCAG contrast checks (for example in CLIs, `pkg/tui`, or headless tooling), depend on `blooding_core` alone. It has `caps: []` and zero FFI:

```blood
deps: [
    Dep {
        name: "blooding_core"
        source: .Git { url: "https://github.com/vinny/blooding" }
    },
]
```

### Optional icon integration (`blooding_iconify`)

To combine Blooding tokens with [`blood-iconify`](https://github.com/vinny/blood-iconify) without duplicating icon parsing or caching, add the optional adapter in [adapters/iconify/README.md](adapters/iconify/README.md).

## Minimal example

```blood
namespace my_app

@derive(Copy, std.Eq)
enum Msg { Save }

@derive(Copy)
struct State { count: u64 = 0 }

fn draw(s: State, mut v: ui.View<Msg>) {
    let theme = blooding_core.Theme.blooding_dark()
    blooding_ui.surface(mut v, "root", theme, .Background, .None, .S4, .S3) { mut v =>
        blooding_ui.card(mut v, "card", theme, .Elevated, "Counter", "Built with blooding") { mut v =>
            blooding_ui.badge(mut v, "status", theme, .Success, "WCAG AA")
            blooding_ui.button(mut v, "save", "Clicked ${s.count}", theme, .Primary, .Md, false, .Save)
        }
    }
}

fn on(mut s: State, move msg: Msg, move cmds: ui.Cmds<Msg>) -> ui.Cmds<Msg> {
    match move msg {
        .Save => s.count += 1
    }
    move cmds
}

pub fn main() -> u8 {
    provide { ui.WindowHost } {
        ui.run("Blooding Example", 420.0, 260.0, State {}, draw, on)
    }
}
```

## Themes

Built-in presets available via `blooding_core.Theme.from_preset(...)`:

- `BloodingLight` / `BloodingDark` (default brand identity)
- `FluentLight` / `FluentDark` (Fluent 2-inspired optional presets)
- `MinimalLight` / `MinimalDark` (monochrome optional presets)
- `HighContrast` (accessibility preset)

All 7 built-in presets pass the automated WCAG 2.1 AA contrast audit (`theme.audit_contrast()` and `theme.contrast_report()`).

## Packages

| Package | Path | Role |
|---|---|---|
| `blooding_core` | `.` | Pure (`caps: []`, zero FFI): color math, WCAG contrast, scales, themes, diagnostics |
| `blooding_ui` | `packages/ui` | Single GUI dependency: `pkg/ui` bridge, typed utilities, and themed components |
| `blooding_playground` | `packages/playground` | Interactive catalog, theme/density switcher, variant matrix, and contrast inspector |
| `blooding_iconify` | `adapters/iconify` | Optional adapter (`caps: []`) passing Blooding tokens to `blood-iconify` |

See [docs/architecture.md](docs/architecture.md) and [docs/decisions/](docs/decisions/) for design details.

## Development

```sh
blood pkg lock
blood check . && blood test tests/ && blood lint .
blood check packages/ui && blood test packages/ui/tests/ && blood lint packages/ui
blood check packages/playground && blood test packages/playground/tests/ && blood lint packages/playground
blood check adapters/iconify && blood test adapters/iconify/tests/ && blood lint adapters/iconify
```

Run the interactive playground:

```sh
blood run blooding_playground.main
```

Render a headless PNG screenshot (where the target GPU backend is available):

```sh
blood build packages/playground -o build/playground.exe
./build/playground.exe --headless-render docs/assets/playground-dark.png --frames 2
```

## AI Disclosure

This project is developed with the help of AI coding assistants. Architecture decisions, design direction, reviews, and testing are performed by the maintainer.

## License

MIT - Copyright (c) 2026 Vinny. See [LICENSE](LICENSE).
