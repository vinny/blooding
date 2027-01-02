# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.2] - 2027-01-02

### Changed
- Updated target toolchain and CI workflow to Blood `0.0.30` (re-locked `package.lock`; no breaking API changes affected `blooding`).
- Updated Blood version references across docs, Playground badge/alert, and GitHub Pages site.

## [0.2.1] - 2026-12-31

### Changed
- Updated target toolchain and CI workflow to Blood `0.0.29` (re-locked `package.lock`; no breaking API changes affected `blooding`).
- Updated Blood version references across docs, Playground badge/alert, and GitHub Pages site.

## [0.2.0] - 2026-12-30

### Changed (Breaking)
- Renamed package namespaces to match their exact `package.blood` names so Blood `0.0.28` accepts them as external dependencies:
  - `blooding.core` -> `blooding_core`
  - `blooding.ui` -> `blooding_ui`
  - `blooding.playground` -> `blooding_playground`
  - `blooding.iconify` -> `blooding_iconify`
- Updated `README.md`, `adapters/iconify/README.md`, and `site/index.html` examples accordingly.

## [0.1.2] - 2026-12-30

### Changed
- Updated target toolchain and CI workflow to Blood `0.0.28` (re-locked `package.lock`; no breaking API changes affected `blooding`).
- Updated Blood version references across docs, Playground badge/alert, and GitHub Pages site.

## [0.1.1] - 2026-12-30

### Changed
- Updated target toolchain and CI workflow to Blood `0.0.27` (re-locked `package.lock`; no breaking API changes affected `blooding`).
- Updated Blood version references across docs, Playground badge/alert, and GitHub Pages site.

## [0.1.0] - 2026-12-29

### Added
- Repository skeleton, MIT license, funding configuration, and `.gitignore`.
- `AGENTS.md` with project conventions and Blood `0.0.26` rules.
- `README.md` with overview, architecture summary, requirements, and AI disclosure.
- `docs/platform-support.md` capability matrix grounded in Blood `0.0.26` `pkg/ui`.
- `docs/architecture.md` layered architecture built over `pkg/ui`, `pkg/ui/tokens`, `pkg/color`, and `pkg/motion`.
- `docs/decisions/0001-layer-on-blood-pkg-ui.md` recording the decision to layer on Blood's native `pkg/ui`.
- Pure `blooding_core` package (`caps: []`, zero FFI) with `package.blood` and `workspace.blood`.
- Color helpers (`Rgb`, `Rgba`, `LinearRgba`), sRGB-to-linear conversion, luminance, and WCAG 2.1 contrast ratio math.
- Primitive brand palette and scales (density, spacing, radius, elevation, layer, border width, breakpoints, motion durations, typography roles, control sizing).
- Semantic theme model with built-in `Blooding Light`, `Blooding Dark`, and `Blooding High Contrast` themes plus override helpers.
- Theme contrast audit diagnostics (`Theme.audit_contrast`) and unit tests.
- `blooding_ui` workspace package (`packages/ui`) bridging `blooding_core` tokens and themes onto Blood's native `pkg/ui`.
- Color, typography, insets, and box bridge helpers in `packages/ui/src/bridge.blood`.
- Semantic `surface`, `heading`, `body_text`, `caption`, `divider`, `surface_style`, `text_style`, and `button_style` helpers in `packages/ui/src/surface.blood`.
- Headless UI rendering tests using `ui.Scene`, `ui.FakeShell`, and `ui.OutlineText`.
- Essential themed components in `blooding_ui`: `button`, `card`, `badge`, `alert`, `checkbox`, `switch`, and `text_field` (with `TextFieldProps`).
- Headless interaction tests verifying `button`, `checkbox`, and `switch` activation via `ui.Scene.input_with`.
- `blooding_playground` workspace package (`packages/playground`) with live theme/density switching, reduced-motion toggle, WCAG contrast audit inspector, component catalog, and headless tests.
- Optional `blooding_iconify` adapter (`adapters/iconify`) providing tokenized `IconSize`, `rgb_to_hex_string`, and `ThemedIconSpec` for `blood-iconify` without duplicating parsing or caching.
- *Organic Flow* SVG brand assets in `logo/` (symbol, monochrome, reversed, horizontal wordmark).
- GitHub Actions CI workflow (`.github/workflows/blood-tests.yml`) and updated `README.md` with logo header and CI badge.
- Optional themes `FluentLight`, `FluentDark`, `MinimalLight`, and `MinimalDark`, plus `ThemePreset`, `Theme.from_preset`, and `Theme.contrast_report`.
- Made `blooding.core.Theme` `Copy` by storing `ThemePreset` instead of a text field, eliminating borrow-checker friction across `ui.View` helpers.
- Tailwind-inspired typed composition utilities in `packages/ui/src/utilities.blood`.
- Expanded component catalog in `packages/ui`: `button_group`, `segmented_control`, `tabs`, `list_item`, `breadcrumbs`, `avatar`, `progress`, `skeleton`, `accordion`, `toast`, and `dialog`.
- Rebuilt `blooding_playground` with sidebar navigation, live theme/density/accent controls, button variant matrix, contrast report view, and code snippet accordion.
- Real native GPU screenshot `docs/assets/playground-dark.png` rendered via Blood `0.0.26` Windows D3D12 + DirectWrite backend.
- Real native Light theme screenshot `docs/assets/playground-light.png` and animated WebP preview `docs/assets/playground-preview.webp` cycling smoothly between Dark and Light.

### Changed
- Updated brand SVGs in `logo/` to the approved Kinetic Italic Drip `B` symbol.

### Added
- Self-contained GitHub Pages demo site (`site/index.html`, `site/assets/playground-preview.webp`) and deploy workflow (`.github/workflows/pages.yml`).
- Expanded `README.md` with dependency instructions, minimal example, Tailwind/Bootstrap/Fluent 2 inspiration notes, theme list, and screenshot (using `-` instead of em-dash).
