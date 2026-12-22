# Squads & Recipes

Launch single agents, `hc` templates, multi-agent **Squad tabs**, or reusable multi-tab workspace **`[[recipe]]`** layouts.

---

## Unified Agent & Template Launcher (`prefix+t` / `prefix+Shift+A`)

Both **`prefix+t`** and **`prefix+Shift+A`** (or clicking **`+`** on the tab bar) open the unified Launcher showing:
- Plain interactive **Terminal** shell
- Installed coding agents on `$PATH` (local or remote SSH machine)
- Live `herdr-core` templates from `~/.config/herdr-core/templates/`

### Shortcuts Inside the Launcher

| Key | Action |
| --- | --- |
| `1..9` / `Enter` | Launch highlighted agent/template (or launch queued Squad tab) |
| `^l` | Open inline **Model Picker** for the highlighted agent (`Tab`/arrows cycle presets, `Enter` applies, blank resets to default) |
| `^a` | **Add** the highlighted agent (with its chosen model) or shell to the **Squad Tray** (up to 6 panes) |
| `^x` | **Pop** the last pane off the Squad Tray |
| `^k` / `Tab` | Enter an optional **Task prompt** scoped to the selected agent or queued Squad (`Esc` clears it) |
| `^w` | **Save** the queued Squad Tray as a reusable `[[recipe]]` in `config.toml` |
| `^t` / `^v` / `^s` | Choose target: new Tab / Split Vertical / Split Horizontal |

> **Note:** `^l` is only shown for agents with a verified or user-configured `model_flag` (see [Configuration](Configuration#custom-agents--overrides-agentskey)).

---

## Multi-Agent Squad Tabs

1. Open the Launcher (`prefix+t` or `prefix+Shift+A`).
2. Highlight an agent, press **`^l`** to pick a model (optional), and press **`^a`** to queue it in the Squad Tray.
3. Repeat for up to 6 panes (agents or shells).
4. Optionally press **`^k`** to attach a task prompt.
5. Press **`Enter`** to spawn a single tab with balanced equal-width side-by-side splits, or **`^w`** to save the squad as a named `[[recipe]]`.

Each pane header displays the active **model tag** (e.g. `opus`, `gpt-5.4`) and **live working duration** (`42s`, `3m`) alongside its terminal address.

---

## Workspace Layout Recipes (`[[recipe]]`)

Capture your current multi-tab / split workspace at any time:

```sh
ship recipe save fullstack
```

Or declare recipes in `~/.config/ship-herdr/config.toml`:

```toml
[[recipe]]
name = "fullstack"
description = "Claude + Codex reviewer + test watcher"
cwd = "~/code/my-app"

[[recipe.tabs]]
name = "Code"

[[recipe.tabs.panes]]
name = "Lead"
agent = "claude"
model = "opus"
task = "{{task}}"

[[recipe.tabs.panes]]
name = "Reviewer"
agent = "codex"
model = "gpt-5.4"
args = ["--full-auto"]
split = "vertical"
ratio = 0.50
target = 0

[[recipe.tabs.panes]]
name = "Tests"
command = "go test ./..."
split = "horizontal"
ratio = 0.70
target = 1

# Optional: stack a pane into the same tile as a clickable mini-tab header,
# or mount a built-in widget ("spaces"|"herd"|"files"|"changes"|"board") as a pane:
[[recipe.tabs.panes]]
name = "Changes"
widget = "changes"
split = "stack"
target = 1
```

### Pane Widgets & BSP Stack Panes

Any built-in widget (`spaces`, `herd`, `files`, `changes`, `board`) can be opened as a regular tab or split pane via `[[recipe.tabs.panes]]` (`widget = "..."`), the Launcher (`prefix+t`), `ship tab --widget <kind>`, or `ship split --widget <kind>`. Any terminal or widget panes can also be stacked inside a single tile with clickable mini-tab headers (`split = "stack"`, `ship split --stack`, `ship pane stack`/`unstack`, or the Pane Menu `prefix+.` → `[+Stack]`, `[Next]`/`[Prev]`, `[u Unstack]`).

### Running Recipes

- **CLI:**
  ```sh
  ship recipe list
  ship recipe run fullstack --here --task "Implement OAuth refresh" --cwd ~/code/my-app
  ```
- **TUI:** Open Command Palette (`prefix+ctrl+p`) and search `Recipe: fullstack`.

`{{task}}` is substituted strictly as an argv element on agent panes (never shell-interpolated into raw shell commands). If `--task` is passed to a recipe with no agent pane that can accept it, `ship` fails cleanly before spawning any terminals.
