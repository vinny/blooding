<div align="center">

<h1>
  <img src="logo/blooding-symbol.svg" alt="Blooding symbol" width="36" height="36" valign="middle" />
  &nbsp;blooding
</h1>

*Shape interfaces. Build natively.*

A native-first design system for [Blood](https://github.com/anomalyco/blood).

[![Blood Tests](https://github.com/vinny/blooding/actions/workflows/blood-tests.yml/badge.svg)](https://github.com/vinny/blooding/actions/workflows/blood-tests.yml)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/vinny1)

</div>

---

## Overview

**Blooding** is a native-first design system for building consistent, accessible, and expressive interfaces in Blood. It layers design tokens, themes, typed composition helpers, components, accessibility contracts, and an interactive playground on top of Blood's built-in native UI stack (`pkg/ui`, `pkg/ui/tokens`, `pkg/color`, and `pkg/motion`).

Blooding is its own design system — it is not a port of Tailwind, Bootstrap, or Fluent 2, and it does not wrap HTML, CSS, or a WebView as a rendering layer.

## Requirements

- **Blood `0.0.26`** (pre-alpha). APIs may change across compiler releases.
- Platform toolchains depend on the target backend you build for (see [docs/platform-support.md](docs/platform-support.md)).

## Packages

- **`blooding_core`** (`.`, pure, `caps: []`): color helpers, WCAG 2.1 contrast math, primitive and semantic tokens, themes (`Blooding Light`, `Blooding Dark`, `Blooding High Contrast`), and contrast diagnostics.
- **`blooding_ui`** (`packages/ui`): bridge to `pkg/ui`, semantic styles, layout helpers, and themed components (`button`, `card`, `badge`, `alert`, `checkbox`, `switch`, `text_field`, `divider`).
- **`blooding_playground`** (`packages/playground`): interactive playground with live theme/density switching, reduced-motion toggle, contrast audit inspector, and component catalog.
- **`blooding_iconify`** (`adapters/iconify`, pure, `caps: []`): optional adapter passing Blooding theme colors and tokenized sizes to [`blood-iconify`](https://github.com/vinny/blood-iconify) without duplicating parsing or caching.

See [docs/architecture.md](docs/architecture.md) and [docs/decisions/](docs/decisions/) for details.

## Development

```sh
blood pkg lock
blood check . && blood test tests/ && blood lint .
blood check packages/ui && blood test packages/ui/tests/ && blood lint packages/ui
blood check packages/playground && blood test packages/playground/tests/ && blood lint packages/playground
blood check adapters/iconify && blood test adapters/iconify/tests/ && blood lint adapters/iconify
```

To run the interactive playground locally (on platforms with a configured `pkg/ui` backend):

```sh
blood run blooding.playground.main
```

## AI Disclosure

This project is developed with the help of AI coding assistants. Architecture decisions, design direction, reviews, and testing are performed by the maintainer.

## License

MIT — Copyright (c) 2026 Vinny. See [LICENSE](LICENSE).
