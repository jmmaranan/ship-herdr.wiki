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

## Interactive Prompts & Skill Install (`ship prompt`, `ship pick`, `ship skill`)

Scripts and coding agents running inside `ship` can prompt the user via TUI modals and install/update the `ship-herdr` agent skill:

```sh
# Prompt for a line of text (outputs plain text even when piped; --json for structured output)
TAG=$(ship prompt --title "Release" --default "v0.3.7" "Tag version?")

# Present a filterable picker modal (positional choices or newline-delimited stdin)
ENV=$(ship pick --title "Deploy" dev staging prod)
BRANCH=$(git branch --format='%(refname:short)' | ship pick --title "Switch branch")

# Cancelled prompts exit with status 130 (errors/timeouts exit 1)

# Install or update the ship-herdr runtime agent skill (SKILL.md)
ship skill install                     # auto-detects installed agent config dirs
ship skill install --target all        # installs to ~/.claude/skills/ship-herdr and ~/.agents/skills/ship-herdr
ship skill install --target agy        # Antigravity (~/.gemini/config/skills/ship-herdr/SKILL.md)
ship skill install --target gemini     # Gemini CLI (~/.gemini/skills/ship-herdr/SKILL.md)
ship skill install --dir ./my-skills   # explicit destination (refuses to overwrite non-ship-herdr files without --force)
ship skill print                       # prints embedded skill guide (same as ship --skill)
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

## Hybrid Agent Session Resume (`OSC 7577` + Fallback)

Recover interrupted coding agents after a machine reboot or `herdr-core` restart:

```sh
# Install native OSC 7577 resume hooks (supports --dry-run, uninstall, status)
ship hook install all               # installs for installed agents (skips missing config dirs)
ship hook install claude            # ~/.claude/settings.json (SessionStart)
ship hook install antigravity       # alias: agy; ~/.gemini/config/hooks.json (SessionStart + PreInvocation)
ship hook install codex             # ~/.codex/hooks.json + [features] hooks = true in config.toml
ship hook status

# Emit signed OSC 7577 report (when $OSC7577_TOKEN is set) + ship.resume_* labels
ship resume-emit --agent claude --session <id> -- claude --resume <id>
ship resume-emit --from-claude-hook
ship resume-emit --from-agy-hook
ship resume-emit --from-codex-hook

# Resume interrupted panes in a running ship session (Layer 2 fallback)
ship resume                         # all safely resumable panes
ship resume t5t                     # one specific terminal
ship do agent.resume --terminal t5t

# Clear saved resume metadata (LastAgent, PendingResume, and hc ship.resume_* labels)
ship resume --clear t5t             # one specific terminal
ship resume --clear --all           # all panes with resume metadata
ship do agent.resume_clear --terminal t5t
ship do agent.resume_clear --all true
```

- **Layer 1 (`OSC 7577`):** When `$OSC7577_TOKEN` is set, `herdr-core` recovers the agent natively via `hc __resume` before `ship` even attaches. Hook emitters stamp `ship.resume_shell_pid` and `ship.resume_owner_pid` and use `[agents.<key>]` `run` / `resume_args` overrides from `config.toml` when building the resume command.
- **Codex trust prompt:** Codex hashes hooks by index in `~/.codex/config.toml` and will prompt you to trust the new hook on next launch (and may prompt to re-trust remaining hooks if uninstalling shifts later `SessionStart` entries).
- **Layer 2 (Fallback & Reset):** When a kept terminal comes back at a bare shell, `ship` marks interrupted panes with a `↻` badge in SPACES, HERD, pane headers, and `ship ls`, and recovers them via config-driven `resume_args` / `continue_args` templates (`resume_agents = "prompt"` by default, or `"auto"` / `"off"`), with a collision guard that never runs `--continue` across sibling panes sharing the same folder without exact session IDs. In `"auto"` mode, label-only candidates (without saved `LastAgent` state) always prompt with the exact command instead of auto-launching. Clear stale metadata anytime with `ship resume --clear <terminal>` (or `--all`), Command Palette → *Clear resume metadata*, or Pane Menu `C`.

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
