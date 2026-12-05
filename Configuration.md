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
open_board = ["prefix+i"]
open_launcher = ["prefix+shift+a", "prefix+t"]
command_palette = ["prefix+ctrl+p", "prefix+space"]
```

Legacy aliases `open_notifications` (migrated to `open_board`) and `open_templates` (migrated to `open_launcher`) are migrated automatically on load.
