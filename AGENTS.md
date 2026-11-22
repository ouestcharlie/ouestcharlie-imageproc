# ouestcharlie-imageproc — Agent Working Rules

Rules for AI coding agents working in this repo. Claude Code reads them through the root
`CLAUDE.md`, which imports this file. Project-wide rules and design docs are in the
[ouestcharlie repo](https://github.com/ouestcharlie/ouestcharlie).

## General

- Write all documentation, comments, and user-facing text in American English (e.g., "color" not "colour", "organize" not "organise").
- **All imports at the top of the file** — never use lazy imports inside functions or methods (Python `import`, Rust `use`).

## Rust (`image-proc`)

- Used only for performance-critical operations (e.g., AVIF grid assembly)
- Keep the CLI interface minimal and well-documented

## Protocol Versioning

When changing the JSON protocol between Python and the `image-proc` binary (new request or
response fields, new commands, or changed behavior), **bump both**:

1. `image-proc/Cargo.toml` → `version = "X.Y.Z"` (minor for compatible additions, major for breaking changes)
2. `IMAGE_PROC_PROTOCOL_MAJOR_VERSION = X` in `src/ouestcharlie_imageproc/image_proc.py`

The major component must match: `image-proc` validates `protocol_version` in every incoming
JSON request and returns an in-band error if the major differs. No subprocess overhead — no
`--version` call needed.
