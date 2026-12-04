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
