---
name: para
description: >-
  Manages a symlink-based PARA workspace (01-Projects, 02-Areas, 03-Resources,
  04-Archives) on macOS, Linux, and WSL without moving existing repositories or
  files. Use when creating, organizing, listing, archiving, unlinking, or
  auditing PARA symlinks, or when setting up a clean terminal- and AI-friendly
  developer workspace.
---

# Symlink-Based PARA Workspace Skill

Organize repositories, dotfiles, and reference folders using Tiago Forte's **PARA Method** (`Projects`, `Areas`, `Resources`, `Archives`) implemented purely with **POSIX symlinks** under `$PARA_HOME` (default: `~/PARA`).

Your real files and Git repositories stay exactly where they belong (for example under `~/Developer/<github-owner>/<repo>` or `~/.agents/skills`). `$PARA_HOME` acts as an actionability-ordered navigation layer that works natively in terminals, editors, and AI coding agents.

> **Platform scope:** Designed for **macOS, Linux, and Windows via WSL**. Native Windows symlinks require different APIs and typically Developer Mode or Administrator privileges.

---

## 1. Core Principles

1. **Never move source directories to organize PARA.** Create, move, or unlink **symlinks only**.
2. **Always use absolute target paths** when creating symlinks so renaming or reorganizing folders inside `$PARA_HOME` never breaks links.
3. **Never delete a symlink with `rm -rf <link>/`.** A trailing slash follows the symlink and deletes the **real directory's contents**. Always use `unlink <link>` (or `rm <link>` with no trailing slash).
4. **Use numeric prefixes (`01-` to `04-`)** so top-level folders always sort in PARA order rather than alphabetically.
5. **Keep Git clone names untouched.** If two accounts have a repo with the same name, give the symlink a descriptive alias instead of renaming the remote repo.
6. **Keep `living-docs` inside repositories untouched.** Do not create `01-Projects/`..`04-Archives/` inside an individual Git repo.

---

## 2. Workspace Layout

```text
~/PARA/                         # $PARA_HOME (configurable)
├── 01-Projects/                # Active work with a clear goal and deadline
├── 02-Areas/                   # Ongoing responsibilities with no end date
│   ├── branding/               # Optional sub-areas for clean grouping
│   ├── clients/
│   ├── open-source/
│   └── agent-workflow/
├── 03-Resources/               # Reference material, courses, and learning repos
└── 04-Archives/                # Inactive, completed, or paused symlinks
```

### Category Decision Rules

| Category | Definition | Typical Examples |
| :--- | :--- | :--- |
| `01-Projects` | Has a finish line, deliverable, or active deadline | Active feature launch, client MVP, migration, upcoming talk |
| `02-Areas` | Ongoing standard or responsibility with no end date | Personal brand sites, pitch templates, client maintenance, IoT home lab, AI skills (`~/.agents/skills`) |
| `03-Resources` | Passive reference or learning topic | Course repos, tutorials, boilerplate catalogs, design references |
| `04-Archives` | No longer active from any of the three above | Finished client apps, paused experiments, old courses |

When unsure between `02-Areas` and `03-Resources`, place the symlink where you would **most likely look for it while working**.

---

## 3. Execution Backend

1. **If the `para` CLI binary is installed** (`command -v para`), prefer it for deterministic operations (`para init`, `para add`, `para mv`, `para rm`, `para ls`, `para doctor`).
2. **Otherwise**, use the standard POSIX shell commands below.

Set the workspace root if not already defined:

```bash
PARA_HOME="${PARA_HOME:-$HOME/PARA}"
```

---

## 4. Standard Operations (POSIX Shell)

### 4.1 Initialize the Workspace

```bash
mkdir -p "$PARA_HOME"/{01-Projects,02-Areas,03-Resources,04-Archives}
```

Create optional sub-areas inside `02-Areas/` only as needed:

```bash
mkdir -p "$PARA_HOME/02-Areas/agent-workflow"
```

### 4.2 Add a Symlink

Always pass an **absolute path** as the target:

```bash
# Default name (same as target basename)
ln -sfn "/absolute/path/to/target" "$PARA_HOME/01-Projects/target"

# Custom alias (useful when two GitHub accounts share a repo name)
ln -sfn "/absolute/path/to/owner-b/my-app" "$PARA_HOME/01-Projects/owner-b-my-app"

# Dotfile directory (works natively unlike macOS Spotlight Smart Folders)
ln -sfn "$HOME/.agents/skills" "$PARA_HOME/02-Areas/agent-workflow/skills"
```

> Using `ln -sfn` prevents accidentally nesting a symlink inside an existing symlinked directory when updating a link.

### 4.3 Move / Archive a Symlink

Moving a symlink between categories never touches the real directory:

```bash
# Archive a finished project
mv "$PARA_HOME/01-Projects/my-app" "$PARA_HOME/04-Archives/my-app"

# Promote a resource or archived item to active project
mv "$PARA_HOME/04-Archives/my-app" "$PARA_HOME/01-Projects/my-app"
```

### 4.4 Remove (Unlink) a Symlink Safely

```bash
unlink "$PARA_HOME/04-Archives/my-app"
```

Before running `unlink`, verify the path is actually a symlink:

```bash
test -L "$PARA_HOME/04-Archives/my-app" && echo "is symlink" || echo "NOT a symlink — abort"
```

### 4.5 List Contents and Resolved Targets

```bash
find "$PARA_HOME" -type l | sort | while read -r link; do
  printf "%s -> %s\n" "${link#$PARA_HOME/}" "$(readlink "$link")"
done
```

### 4.6 Audit Health (Broken & Duplicate Links)

**Find broken (dangling) symlinks** *(compatible with both macOS BSD `find` and GNU `find`)*:

```bash
find "$PARA_HOME" -type l ! -exec test -e {} \; -print
```

**Find duplicate targets** (same target linked in more than one place):

```bash
find "$PARA_HOME" -type l -exec readlink {} \; | sort | uniq -d
```

**Count total symlinks:**

```bash
find "$PARA_HOME" -type l | wc -l
```

---

## 5. Recommended Developer Directory Pairing

Pairing `~/PARA/` with owner-scoped flat directories works especially well for multi-account GitHub workflows:

```text
~/Developer/
├── <github-owner-a>/    # flat git repos (no *-projects category buckets)
├── <github-owner-b>/    # flat git repos (scoped with git includeIf)
└── learning-center/     # courses, tutorials, challenges
```

- **Physical layout (`~/Developer/`)** answers: *"Who owns this repo?"*
- **PARA layout (`~/PARA/`)** answers: *"What is its current actionability status?"*

This lets you keep remote repository names and `includeIf` Git configs clean while grouping freely by topic or client inside `~/PARA/`.

---

## 6. Agent Behavior Rules

When acting on the user's PARA workspace:

1. **Inspect before modifying.** Check existing links and confirm the target path exists (`test -e "$target"`) before creating a symlink.
2. **Never rename, move, or delete real repositories** unless the user explicitly asks to reorganize physical folders.
3. **Always verify zero broken symlinks** after any batch creation, move, or physical rename (`find "$PARA_HOME" -type l ! -exec test -e {} \; -print`).
4. **Confirm before overwriting** an existing symlink that points to a different target.
5. **Respect `rg` / `find` symlink defaults:** when searching *across* `$PARA_HOME`, pass `-L` (follow symlinks) only when intended; when given a specific symlinked directory path directly, tools work transparently.
6. **Keep reports concise:** show the created/moved/removed link paths and their resolved targets.

---

## 7. Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Broken symlink reported by audit | Target directory was moved, renamed, or deleted | Update with `ln -sfn /new/abs/path /path/to/link` or remove with `unlink` |
| `rg` or `find` returns no matches from `~/PARA` | Tools skip symlinks by default when starting at a parent directory | `cd` into the symlinked folder or pass `-L` (`rg -L`, `find -L`) |
| Same repo exists in two GitHub accounts | Identical folder basenames | Use a prefixed alias symlink (e.g., `org-repo-name`) while leaving both clones untouched |
| Symlink inside symlinked folder accidentally created | Used `ln -s` without `-n` on an existing link | Remove the nested link inside the target with `unlink`, then recreate with `ln -sfn` |
