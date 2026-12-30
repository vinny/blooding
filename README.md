<div align="center">

# blooding

*Shape interfaces. Build natively.*

A native-first design system for [Blood](https://github.com/anomalyco/blood).

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/vinny1)

</div>

---

## Overview

**Blooding** is a native-first design system for building consistent, accessible, and expressive interfaces in Blood. It layers design tokens, themes, typed composition helpers, components, accessibility contracts, and an interactive playground on top of Blood's built-in native UI stack (`pkg/ui`, `pkg/ui/tokens`, `pkg/color`, and `pkg/motion`).

Blooding is its own design system — it is not a port of Tailwind, Bootstrap, or Fluent 2, and it does not wrap HTML, CSS, or a WebView as a rendering layer.

## Requirements

- **Blood `0.0.26`** (pre-alpha). APIs may change across compiler releases.
- Platform toolchains depend on the target backend you build for (see [docs/platform-support.md](docs/platform-support.md)).

## Architecture

- **`blooding_core`** (pure, `caps: []`): primitive and semantic tokens, themes (Light/Dark), resolved styles, variants, and diagnostics.
- **`blooding_layout`**: typed composition and layout helpers built over `ui.Box`.
- **`blooding_components`**: themed, accessible components layered over `pkg/ui` and `pkg/ui/kit`.
- **`blooding_themes`**: built-in themes (`Blooding Original`, optional Fluent 2 / Minimal / High Contrast themes).
- **`blooding_iconify`**: optional adapter consuming [`blood-iconify`](https://github.com/vinny/blood-iconify) without duplicating icon parsing or caching.
- **`blooding_playground`**: interactive catalog, theme studio, accessibility inspector, and deterministic QA harness.

See [docs/architecture.md](docs/architecture.md) and [docs/decisions/](docs/decisions/) for details.

## Development

```sh
blood check .
blood test tests/
blood lint .
```

## AI Disclosure

This project is developed with the help of AI coding assistants. Architecture decisions, design direction, reviews, and testing are performed by the maintainer.

## License

MIT — Copyright (c) 2026 Vinny. See [LICENSE](LICENSE).
