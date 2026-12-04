# CLI & `ship doctor`

Drive any live `ship` TUI session from shells, scripts, or coding agents over its per-session Unix control socket. Piped stdout automatically emits JSON (`--json` forces JSON on a TTY; `--text` forces human-readable output).

---

## Common Commands

```sh
# Inspect & navigate (ls falls back headlessly if no TUI is attached)
ship ls
ship status
ship focus t7
ship focus alert

# Spawn tabs, splits & workspaces (supports --model, --task, --no-focus)
ship tab --no-focus --model opus claude "Audit auth middleware"
ship split -v --model gpt-5.4 codex
ship ws new ~/code/api --name api

# Pane layout & management
ship pane break
ship pane move --to 2 -v
ship pane join t7 -h
ship pane layout main-left    # equalize|even-h|even-v|main-left|main-top|tiled|rotate|cycle

# Panels, drawers, notifications & agent state
ship sidebar show --group agent --sort attention --dir desc
ship files open --refresh
ship changes open
ship toast "Build passed"
ship pin t7
ship unread t7 --off
```

---

## Generic Action Runner (`ship do`)

Every TUI action is exposed via `ship do <command>` (inspect offline with `ship commands`):

```sh
ship commands
ship do tab.new --name "Review" --argv '["claude"]' --task "Review diff" --wrap_agent true --focus false
ship do pane.split '{"direction":"down","pane":"p3","focus":false}'
ship do ui.toast --message "PR ready for review"
```

Coding agents can print the full embedded runtime guide anytime with `ship --skill`.

---

## Diagnostics & Bug Reports (`ship doctor`)

Run **`ship doctor`** to verify your setup (read-only; never auto-starts an `hc` daemon):

```sh
ship doctor            # human-readable health summary
ship doctor --json     # structured JSON output
ship doctor --report   # sanitized Markdown bundle ready to paste into a GitHub bug report
```

Checks performed:
- **Terminal & Clipboard:** `$TERM`, `$COLORTERM`, truecolor detection, native clipboard backends (`wl-copy`, `xclip`, `xsel`, `pbcopy`) + OSC 52
- **Config & Keybinds:** `config.toml` parse diagnostics, `[agents.<key>]` validation, and keybinding conflict detection
- **`herdr-core` (`hc`):** binary lookup, live daemon version/PID/holders/linger status, and sanitized live terminal status table (immediately distinguishes `hc` status issues from `ship` UI issues)
- **Control Socket:** live `ship` TUI ping (`Op: "status"`) and stale-socket hints
- **Agents:** detected startable coding agents on `$PATH` (and `--model` support)

`--report` automatically redacts `$HOME` (`~`), IP addresses, status message contents, and remote machine names (`remote-1/t3`).

---

## Shell Completions

```sh
# Bash
source <(ship completion bash)

# Zsh (with compinit enabled)
ship completion zsh > "${fpath[1]}/_ship"

# Fish
ship completion fish > ~/.config/fish/completions/ship.fish
```
