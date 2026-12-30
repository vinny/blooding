# AGENTS.md

Rules for working on `blooding`. Read this file before editing code or docs.

## Project Identity
- Name: **Blooding** (wordmark: `blooding`, lowercase).
- Slogan: *Shape interfaces. Build natively.*
- Author / copyright holder: `Vinny`.
- Language: write all code, comments, docs, `README.md`, `CHANGELOG.md`, and commit messages in **English**.

## Git Conventions
- One focused commit per edit.
- Commit messages must be short, natural, human, and in English (no AI-sounding fluff).
- Never push, tag, or publish a release without explicit approval from the maintainer.

## Blood Toolchain Rules
- Target Blood version: **`0.0.26`** (pre-alpha). Verify installed version with `blood --version` before assuming APIs.
- Never invent Blood modules, types, functions, or syntax. Check `blood guide <topic>`, `blood map`, `blood show`, or the local `pkg/` source first.
- Keep `blooding_core` pure: `caps: []`, zero FFI, zero GPU or OS dependencies. Use `test_caps` only for tests.
- Isolate optional integrations (such as `blood_iconify_ui`) and platform-specific code in separate workspace packages.
- Do not duplicate `blood-iconify` parsing, caching, alias resolution, or rendering. Consume it through an optional adapter package.
- Validate changes with the real CLI commands:
  - `blood check .`
  - `blood test tests/`
  - `blood lint .`

## Design & Architecture Rules
- Layer over Blood's built-in `pkg/ui`, `pkg/ui/tokens`, `pkg/color`, and `pkg/motion`. Do not reimplement OS renderers or window hosts.
- Never claim a platform backend is supported without verifying it on real APIs or hardware. Document limits and fallbacks explicitly in `docs/platform-support.md`.
- Components consume semantic tokens, never hardcoded brand hex colors.
- Treat accessibility (roles, labels, focus order, visible focus, contrast, reduced motion, text scaling) as a core requirement from the start.
- Keep `README.md` practical and focused (no development phase or status trackers).
- Keep brand assets aligned with the *Organic Flow* concept (no literal blood drops or medical icons).
