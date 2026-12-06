# ship-herdr (`ship`) Wiki

Welcome to the **`ship-herdr`** documentation — an unofficial Go TUI workspace manager and live CLI controller for [`herdr-core`](https://github.com/herdrdev/herdr-core) (`hc`).

## Guides

- **[Configuration & Custom Agents](Configuration)** — `~/.config/ship-herdr/config.toml` reference, `[agents.<key>]` custom agent overrides, `[agent_models]`, themes, `dim_inactive_panes`, and keybindings.
- **[Squads & Recipes](Squads-and-Recipes)** — Using the unified Agent & Template Launcher (`prefix+t` / `prefix+Shift+A`), Model Picker (`^l`), Multi-Agent Squad Tray (`^a`/`^x`/`^w`), and `[[recipe]]` templates with `{{task}}`.
- **[Agent Board & HERD Triage](Agent-Board-and-Herd)** — Kanban Agent Board View (`prefix+i`), HERD triage shortcuts (`y`/`n`/`r`/`c`/`e`/`z`), Snooze/Settle, and live working timers.
- **[CLI & `ship doctor`](CLI-and-Doctor)** — Driving a live `ship` TUI from shells or coding agents (`ship ls`, `tab`, `split`, `pane`, `do`), shell completions, and sanitized bug reports via `ship doctor --report`.
- **[Remote SSH & Git Worktrees](Remote-SSH-and-Worktrees)** — Managing remote SSH machines, native `hc file.read` remote previews, `ship wt`, and `.ship.toml` worktree hooks.

## Core Mental Model

- **`herdr-core` (`hc`) owns the terminals:** Detaching (`prefix+q`) or restarting `ship` never kills running shells or agents.
- **`ship` is the live TUI + CLI layer:** Workspaces, tabs, BSP splits, pins, and triage state persist through `hc` and stay interoperable with `herdr-app`.
- **Default prefix:** `Ctrl+B` (rebindable in `config.toml` or via `prefix+?`).

## New Workspace Picker (`prefix+Shift+N`)

Press **`prefix+Shift+N`** to open a local workspace from the interactive directory browser:

- Type to filter subfolders live (`Tab` / `→` to complete or drill in, `←` to go up, `Ctrl+H` / `Alt+.` to toggle hidden folders).
- **Create missing folders (`mkdir -p`):** When you type a valid non-existent local path (including nested paths like `~/projects/new-app` or `~/projects/new-app/`), `ship` offers a **`+ Create <path>`** row (`+ new` badge):
  - If existing folders match your filter, `+ Create` appears **after** the matches so pressing `Enter` still opens the highlighted match.
  - If no folders match, `+ Create` is selected first — press `Enter` or click it to create the directory tree (`mkdir -p`) and open the workspace immediately.
  - Clicking **Open Here** never creates folders silently; it prompts you to select `+ Create` explicitly.
  - Paths targeting an existing file, dangling symlink, file-in-path, or unsupported `~user` prefix are rejected safely.
