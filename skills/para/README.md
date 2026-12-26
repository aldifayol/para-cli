# `para` Agent Skill

A portable AI Agent Skill for managing a **symlink-based PARA workspace** (`01-Projects`, `02-Areas`, `03-Resources`, `04-Archives`) on **macOS, Linux, and Windows (WSL)**.

Read [SKILL.md](SKILL.md) for the complete specification, safety rules, and POSIX command reference.

## Why Symlink-Based PARA?

- Leaves your real repositories, Git remotes, and `includeIf` configs untouched.
- Works seamlessly in terminals, editors, and AI coding agents (including dotfiles like `~/.agents/skills`).
- Lets you use custom aliases when two GitHub accounts share a repo name.
- Makes archiving safe (`mv` symlink to `04-Archives/`) and removal safe (`unlink`, never `rm -rf`).

## Installation

### Option 1: Symlink into your agent skills directory

```bash
git clone https://github.com/aldifayol/para-cli.git
ln -sfn "$(pwd)/para-cli/skills/para" "$HOME/.agents/skills/para"
```

### Option 2: Copy directly

```bash
cp -R para-cli/skills/para "$HOME/.agents/skills/para"
```

## Quick Start

Ask your AI agent things like:

- *"Initialize my `~/PARA` workspace."*
- *"Add `~/Developer/my-org/my-app` to `01-Projects`."*
- *"Move `my-app` from `01-Projects` to `04-Archives`."*
- *"Audit `~/PARA` for broken or duplicate symlinks."*

## Platform Notes

- **macOS & Linux:** Supported out of the box.
- **Windows (WSL):** Supported out of the box inside WSL.
- **Windows (native):** Not currently targeted (different symlink APIs and permission requirements).

## Related

Part of [`para-cli`](../../README.md) — a companion Rust CLI (planned) that serves as a deterministic backend for this skill.
