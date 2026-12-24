# Configuration & Custom Agents

`ship-herdr` stores global settings at **`~/.config/ship-herdr/config.toml`** (respecting `$XDG_CONFIG_HOME`). You can edit most settings live via **`prefix+s`** (Settings) and **`prefix+?`** (Keybindings Editor), or edit `config.toml` directly — **`ship` automatically hot-reloads external edits** (debounced, atomic-rename safe, zero idle CPU, and deferred while Settings or dirty Keybindings is open). Broken TOML files preserve your previous working config and surface a diagnostic toast. Manual reload is still available via **`prefix+Shift+R`**.

---

## General & Visual Settings

```toml
theme = "auto"                # "auto" / "omarchy", or built-in: catppuccin, tokyo_night, dracula, nord, gruvbox, one_dark, solarized, terminal, ...
focus_color = "theme"         # "theme", "peach", "coral", "amber", "ember", "rose", "lavender", "sage", "sky", "accent", or "#rrggbb"
row_density = "comfortable"   # "comfortable" or "compact"
icon_style = "unicode"        # "unicode", "nerd", or "off"
status_indicators = "dots"    # "dots" or "symbols"
animate_spinner = true        # 10Hz spinner only while an agent is actively working (0 idle CPU)
dim_inactive_panes = false    # subtly dim unfocused split panes (never dims blocked/error panes)
graphics = "auto"             # "auto" (local panes on Ghostty/Kitty), "all" (also inline t=d on remote SSH panes), or "off"

notifications = "auto"        # "auto", "osc", "desktop", or "off"
bell_on_alert = false

layout_mode = "auto"          # "auto", "desktop", or "mobile"
panel_orientation = "auto"    # "auto", "horizontal", or "vertical"
panel_swapped = false
sidebar_visible = true
sidebar_panel_mode = "tabbed" # "tabbed" or "split"
drawer_panel_mode = "tabbed"  # "tabbed" or "split"
keep_terminals = true         # pass --keep when spawning terminals
confirm_close = true
mouse = true
scrollback_lines = 2000
editor = ""                   # defaults to $VISUAL / $EDITOR
```

### Pane Graphics (Kitty Graphics Protocol)

When `graphics = "auto"` (default) and `ship` runs inside an outer terminal with true color and Kitty Unicode placeholder (`U=1`) support (**Ghostty** or **Kitty**), local panes automatically support inline Kitty Graphics Protocol clients (`terminal-browser`, `yazi`, `kitten icat`, `timg`, `chafa -f kitty`). On local Linux and macOS sessions where the outer terminal shares POSIX shared memory (verified by startup probe, disabled over SSH), local panes also support confined POSIX shared-memory (`t=s`) transport for high-FPS clients like `terminal-browser` (confined to single-component, current-UID POSIX shared-memory objects, matching direct Ghostty/Kitty behavior for programs writing to a local pane).

Set `graphics = "all"` to also opt in to Kitty graphics on **remote SSH panes** (`<machine>/<id>`): remote panes strictly allow **inline `t=d` payloads only** and never permit shared-memory or file-based transfers (`t=s`, `t=f`, `t=t`). Note that inline `t=d` image data travels over the SSH/Tailscale link, so high-FPS clients like `terminal-browser` can saturate slow or high-latency connections (which is why `"auto"` keeps remote panes off by default). Direct inline placements advance `ship`'s local pane cursor without altering `herdr-core`'s internal cursor state (static scrollback images also clear on detach/reattach until redrawn, while static inline images `<= 512 KiB` automatically re-upload after `$EDITOR` suspend/resume). Cycle live at any time via **Settings (`prefix+s`) → Pane graphics (Kitty)** (`auto` / `all` / `off`) or set `graphics` in `config.toml`.

### Mouse Forwarding in Mouse-Tracking Panes

When `mouse = true` (default) and a running pane app enables terminal mouse tracking (`?9`/`?1000`/`?1002`/`?1003` with X10, UTF-8 `?1005`, SGR `?1006`, URXVT `?1015`, or SGR-Pixels `?1016` — e.g. `terminal-browser`, `nvim`, `htop`, `btop`), `ship` forwards clicks, drags, wheel events, hover motion, and non-link `Ctrl+Click` directly to the pane app instead of intercepting them for `ship` text selection. `Ctrl+Click` / `Alt+Click` on detected URLs, OSC 8 hyperlinks, and `file:line` references still open directly in `ship`, **`Shift+Click` / `Shift+Drag`** bypasses forwarding to select text in `ship`, and **`Shift+Wheel`** on non-fullscreen panes scrolls `ship`'s pane scrollback.

### Local Error Logs & Crash Recovery (`SHIP_LOG_DIR`)

`ship` records pre-scrubbed diagnostic errors in a rolling 256 KiB ring buffer (`errors.jsonl` / `errors.jsonl.1`) and fatal panic traces in `last-crash.md` under **`$XDG_STATE_HOME/ship-herdr/logs/`** (default `~/.local/state/ship-herdr/logs/`, permissions `0700`/`0600`). Set **`SHIP_LOG_DIR`** to override the log directory. Every entry is scrubbed on write (`$HOME`, usernames, IPv4/IPv6, remote hosts, tokens/credentials, ANSI escapes, HTML comments, and Markdown fences). On the next startup after a crash, `ship` opens the interactive **Report Issue** modal so you can inspect, edit, copy, open in browser, submit via `gh` (with confirmation), dismiss, or launch a local troubleshooting agent (`[t]`). See [**CLI & Doctor**](CLI-and-Doctor#bug--crash-reporting--local-troubleshooting-ship-report) for full `ship report` usage.

---

## Custom Agents & Overrides (`[agents.<key>]`)

Add brand-new coding agents or override/fix built-in agent CLI flags without modifying Go code. Changes auto-reload live when saved (or on **`prefix+Shift+R`**) and are validated by **`ship doctor`**.

### Field Reference

| Field | Type | Description |
| --- | --- | --- |
| `name` | `string` | Display name shown in Launcher, pane headers, and HERD |
| `run` | `string[]` | Launch argv (e.g. `["uv", "run", "mybot"]`) |
| `aliases` | `string[]` | Extra binary/process names mapped to this agent (shells & generic interpreters are ignored) |
| `icon` | `string` | Single Unicode glyph (e.g. `"★"`) |
| `nerd_icon` | `string` | Single Nerd Font glyph |
| `color` | `string` | Hex accent color (`"#rrggbb"`) |
| `prompt_flag` | `string` | Flag preceding an initial task prompt (empty = positional; `"-"` clears inherited flag) |
| `prompt_aliases` | `string[]` | Alternate prompt flags recognized for dedup |
| `model_flag` | `string` | Flag preceding a model ID (e.g. `"--model"`; `"-"` disables `--model` on a built-in agent) |
| `model_aliases` | `string[]` | Alternate model flags recognized for dedup/extraction (e.g. `["-m"]`) |
| `models` | `string[]` | Model picker presets shown in Launcher `^l` |
| `disabled` | `bool` | Hide this agent from the Quick Agent Launcher |

### Examples

```toml
# 1. Add a custom agent (including uv / npx / python3 wrappers)
[agents.mybot]
name = "MyBot"
run = ["uv", "run", "mybot-cli"]
aliases = ["mb"]
icon = "★"
color = "#ff8800"
model_flag = "--model"
model_aliases = ["-m"]
prompt_flag = "--prompt"
models = ["fast", "deep"]

# 2. Override a built-in agent whose CLI flags changed
[agents.kiro]
run = ["kiro-cli", "chat"]
model_flag = "--model"
models = ["claude-sonnet-4", "claude-opus-4"]

# 3. Disable --model on a built-in agent
[agents.amp]
model_flag = "-"

# 4. Hide an agent from the Launcher
[agents.aider]
disabled = true

# 5. Customize agent session resume templates ({id} placeholder)
[agents.my_agent]
run = ["my-agent"]
resume_args = ["--thread", "{id}"]    # ["-" ] disables exact-ID resume
continue_args = ["--continue"]        # sole-pane fallback when no ID is known
```

Top-level session recovery options in `config.toml` (also editable in **Settings**):
```toml
resume_agents = "prompt"    # "prompt" (default), "auto" (staggered), or "off"
resume_delay_ms = 150       # stagger delay between auto-resumed agents (0..5000 ms)
```
Built-in `pi` configures `continue_args = ["--continue"]` as the sole-pane Layer 2 fallback when no exact session file/ID is known (and `--session <file|id>` when available via `ship hook install pi` / `--from-pi-hook`, honoring `[agents.pi]` `run` / `resume_args` overrides). For Pi `>= 1.11`, native `OSC 7577` handles Layer 1 while the managed extension provides Layer 2 `hc` labels.

---

## Model Picker Presets (`[agent_models]`)

For quick model preset lists without redefining the full agent entry, use `[agent_models]` (takes priority over built-in defaults):

```toml
[agent_models]
claude = ["opus", "sonnet", "haiku"]
codex = ["gpt-5.4", "o3"]
antigravity = ["gemini-3.1-pro", "claude-opus-4-6"]
```

---

## Keybindings (`[keys]`)

All bindings are configurable in `[keys]` or interactively via **`prefix+?`**.

```toml
[keys]
prefix = ["ctrl+b"]
toggle_spaces = ["prefix+w"]
toggle_herd = ["prefix+a"]
toggle_files = ["prefix+f"]
toggle_changes = ["prefix+d"]
toggle_board = ["prefix+i"]
open_inbox = ["prefix+shift+i"]
open_launcher = ["prefix+shift+a", "prefix+t"]
command_palette = ["prefix+ctrl+p"]
ship_menu = ["prefix+space"]
pane_menu = ["prefix+."]
stack_next = ["prefix+]", "prefix+}"]
stack_prev = ["prefix+{"]
```

Legacy aliases `workspace_picker` → `toggle_spaces`, `focus_herd` → `toggle_herd`, `open_board` / `open_notifications` → `toggle_board`, and `open_templates` → `open_launcher` migrate automatically on load without overriding explicit unbinds (`[]`) or custom bindings. Existing auto-saved `command_palette = ["prefix+ctrl+p", "prefix+space"]` configs also migrate cleanly to `ship_menu = ["prefix+space"]` when `ship_menu` is unset. New defaults (`ship_menu`, `open_inbox`, `pane_menu`, `stack_next`, `stack_prev`) automatically yield per spec if your config already binds those keys to another action or `[[keys.command]]`. Custom non-prefix direct bindings also fire inside focused docks (except during drawer filter input) and return focus cleanly to the terminal.

### Unified Pane & Dock Controls

- **`prefix+x` / `q`:** Hides focused outer docks (`SPACES`/`HERD`, `FILES`/`CHANGES`) without killing background terminals, and closes tab-tiled `PaneWidget` leaves without a kill confirm modal (closing the last pane of the last tab in a workspace still prompts for **Close Workspace** confirmation instead of silently deleting the workspace).
- **`prefix+r` & `prefix+Shift+H/J/K/L`:** Resizes the focused outer dock in screen-space directions (honoring `panel_orientation` and `panel_swapped`, clamping to drag bounds, and preserving dock focus on `Esc`/`Enter`/`q`) or swaps dock sides along the dock axis.
- **`prefix+]` / `}` (`stack_next`) & `prefix+{` (`stack_prev`):** Cycles tabs inside focused BSP **Stack** tiles and outer docks (`SPACES ↔ HERD`, `FILES ↔ CHANGES`), including when triggered via the Command Palette.
- **`prefix+z` / `prefix+h/j/k/l`:** Zooms the focused pane or outer dock everywhere. Directional focus from the edge of a zoomed tab pane crosses into adjacent visible outer docks while keeping `tab.Zoomed` enabled; leaving a zoomed outer dock immediately focuses the restored neighbor pane.
- **`m` / `v` parity:** Both `m` and `v` toggle Split/Tabbed layout on outer docks and inside dock `⋮` menus (`left:machines` uses `M`; menus also include `b` Swap, `o` Orient, and `x` Close). Inside tab-tiled `PaneWidget`s, `m`/`v` toast instead of mutating outer dock layout, and `Tab`/`Backtab` cycles the BSP stack without flipping outer dock tabs.
- **Guards:** Terminal-only actions (`copy_mode`, `search_scrollback`, `edit_scrollback`, `clear_pane`, `paste_image`, `keep_toggle`) and tab-only actions (`break_pane`, `move_pane`, `cycle_pane_layout`) toast safely and preserve focus on docks/widgets (`prefix+Shift+P` still renames agents in `HERD`).
