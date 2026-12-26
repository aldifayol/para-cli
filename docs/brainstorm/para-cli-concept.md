# `para` CLI Concept & Roadmap

- **Date:** 2026-12-27
- **Status:** Draft
- **Goal:** Build a clean, zero-dependency-at-runtime Rust CLI that turns a symlink-based `~/PARA/` workflow into a repeatable, open-source developer tool (and Rust learning/portfolio project).

## Why Symlink-based PARA?

- Works natively in terminal, editors, and AI-driven workflows (`ls`, `cd`, `find`, dotfile targets like `~/.agents/skills`).
- Keeps Git clone paths and owner directories (`~/Developer/<github-owner>/`) untouched.
- Allows custom alias names for symlinks without renaming remote repositories.
- Safe archival (`mv` symlink to `Archives/`) and safe removal (`unlink`, never `rm -rf`).

## Scope for v0.1 (MVP)

1. `para init` — create `01-Projects`, `02-Areas`, `03-Resources`, `04-Archives` under `$PARA_HOME` (default `~/PARA`).
2. `para add <target> <category> [--name <alias>]` — create symlink (support nested paths like `Areas/branding`).
3. `para mv <name> <new-category>` — move symlink across categories.
4. `para rm <name>` — unlink symlink only.
5. `para ls [category]` — list symlinks with resolved targets.
6. `para doctor` — report broken symlinks (`target` missing) and duplicate targets.

## Potential Crates (when ready to implement)

- `clap` (derive) for subcommands and help text.
- `serde` + `toml` for `~/.config/para/config.toml` (only if config file is needed).
- `std::os::unix::fs::symlink` for macOS/Linux (and `std::os::windows::fs::symlink_dir`/`symlink_file` later).

## Distribution Notes

- **macOS & Linux:** Homebrew tap (`brew install aldifayol/tap/para`) via GitHub Releases binaries.
- **Windows:** Homebrew does **not** support native Windows (only WSL). For native Windows, use **Scoop**, **Winget**, or `cargo install`. Note that creating symlinks on native Windows generally requires Developer Mode or Administrator privileges.

## Next Step

Dogfood `~/PARA/` manually for 1–2 weeks to confirm which subcommands and flags are actually used before writing implementation code.
