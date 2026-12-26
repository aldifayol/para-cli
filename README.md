# para

A lightweight Rust CLI for managing a **symlink-based PARA** workspace (`01-Projects`, `02-Areas`, `03-Resources`, `04-Archives`) without moving your existing repositories or files.

> **Status:** Scaffolding / Design phase — currently dogfooding `~/PARA/` manually before implementing features.

## Planned Commands

```text
para init                               # Scaffold ~/PARA/{01-Projects,02-Areas,03-Resources,04-Archives}
para add <path> <category> [--name ...] # Create a symlink in PARA (supports nested areas)
para mv <name> <new-category>           # Move a symlink between PARA categories
para rm <name>                          # Safely unlink without touching target files
para ls [category]                      # List PARA items and their targets
para doctor                             # Detect broken symlinks and duplicate targets
```

## Configuration

- Default root: `~/PARA` (overridable via `PARA_HOME` or `~/.config/para/config.toml`).

## Planned Distribution

- **macOS & Linux:** Homebrew tap (`brew install aldifayol/tap/para`)
- **Cross-platform / Rust users:** `cargo install`
- **Windows (future):** Scoop / Winget *(requires Developer Mode or elevated privileges for symlinks)*

## Development

```bash
cargo build
cargo run
```

See [docs/INDEX.md](docs/INDEX.md) for design notes and brainstorming docs.

## Agent Skill

This repository also ships a standalone AI Agent Skill at [`skills/para/`](skills/para/README.md) that works right away using standard POSIX commands (and will automatically prefer the `para` Rust binary once installed).
