# Remote SSH & Git Worktrees

---

## Multi-Machine SSH Workspaces

`ship` inherits all SSH machines configured in `herdr-core` (`hc machine add <host>`):

- Press **`prefix+m`** to open the **Machines** modal (open a remote workspace, add a new SSH host, reconnect, or forget a machine).
- Remote workspaces show a machine pill on the tab bar and probe remote installed coding agents automatically when opening the Launcher.
- **Remote Files & Changes Drawer:**
  - Text previews use `herdr-core`'s native **`file.read` RPC** with a two-step probe (64 lines first, continuing only if under 128 KiB) so wide remote logs/JSONL don't transfer megabytes over SSH.
  - Binary files, truncated byte sizes, and remote PNG/JPEG/GIF header dimensions fall back cleanly to `machine.exec`.
- **Clipboard Images over SSH:** Press **`prefix+Shift+V`** to upload a local clipboard image to the focused remote pane via `hc`'s `terminal.put` and paste its remote path.

---

## Git Worktrees (`ship wt` / `prefix+Ctrl+W`)

Create, switch, list, remove, and prune linked git worktrees locally or on remote SSH workspaces:

```sh
ship wt ls
ship wt new feat/auth --layout sibling claude "Implement OAuth"
ship wt rm feat/auth --delete-branch
ship wt prune
```

### `SPACES` `PINNED` Focus Group & Worktree Clustering

- **Focus Deck (`PINNED`):** Press `p` or `*` in `SPACES` (or use the `⋮` workspace menu, Command Palette → *Pin / unpin current workspace*, or `ship ws pin [target] [--off]`) to promote active workspaces into a collapsible `★ PINNED (N)` section at the top of `SPACES` (hidden when `0` spaces are pinned). Lower unpinned spaces move under a collapsible `SPACES (M)` header (local-only Focus Mode) or `LOCAL`/`<remote>` machine headers, with compact `@<machine>` tags on remote pinned spaces. `1`–`9` quick-jump (`ModeNavigate` and `prefix+1..9`) follows top-to-bottom visual order (`PINNED` first); CLI/RPC indices (`ship ws select <N>`) stay in storage order for script stability.
- **Worktree Clustering (`w`):** Linked git worktrees sharing `(Machine, CommonDir)` automatically cluster below their open main checkout with a compact 1-cell `↳` prefix (or under a collapsible orphan `⎇ <repo> (N)` header when no main checkout is open). Single standalone worktrees and extra non-worktree spaces (monorepo subdirectories, duplicate checkouts) remain standalone in manual order. `PINNED` takes precedence over clustering. Press `w` in `SPACES` (or Command Palette → *Toggle SPACES worktree clustering*) to toggle clustering; dragging a clustered parent moves its linked worktrees together.

### Global Worktree Defaults (`config.toml`)

```toml
[worktree]
layout = "sibling" # "sibling" (<parent>/.worktrees) or "dedicated" ($XDG_DATA_HOME)
```

### Per-Repository `.ship.toml`

Repositories can ship a `.ship.toml` for worktree defaults, untracked file copying, and setup commands:

```toml
[worktree]
layout = "sibling"
copy_files = [".env", ".env.local"]
setup_cmd = "npm ci"
```

First-time `setup_cmd` execution requires explicit interactive confirmation and is pinned by SHA-256 hash in `ship`'s local trust store so modified hooks re-prompt automatically. On local repositories, `.ship.toml` must live inside the repository — symlinks pointing outside the repository are ignored.
