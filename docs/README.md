## Documentation index

This repo currently has **no application/library code**; these docs are a scaffold so you can keep documentation comprehensive as code is added.

## What’s documented

- **Public API reference**: `API.md`
- **Components reference**: `COMPONENTS.md`
- **Usage & examples**: `USAGE.md`

## Definition: “public”

Document anything that is intended for external consumption, including:

- **Package exports** (e.g., `export` in TS/JS, public modules in Python, public crates/modules in Rust, etc.)
- **Public classes/functions** that are part of the supported surface area
- **UI components** intended for use outside their defining module/package
- **CLI commands** and configuration formats, if applicable

## How to keep docs comprehensive

- Add an entry for each new exported API/component in the relevant doc.
- Include at least:
  - What it does
  - Inputs/outputs (types, constraints)
  - Errors / edge cases
  - Example usage (copy/pastable)
  - Versioning/deprecation notes if applicable
