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

# Spawn tabs, splits & workspaces (supports --model, --task, --no-focus, --widget, --stack)
ship tab --no-focus --model opus claude "Audit auth middleware"
ship tab --widget board
ship split -v --model gpt-5.4 codex
ship split --widget changes
ship split --stack claude
ship ws new ~/code/api --name api

# Pane layout, stacking & management
ship pane break
ship pane move --to 2 -v
ship pane join t7 -h
ship pane stack [pane] [--target <pane>]
ship pane unstack [pane] [-v|-h]
ship pane layout main-left    # equalize|even-h|even-v|main-left|main-top|tiled|rotate|cycle

# Panels, drawers, notifications & agent state
ship sidebar show --group agent --sort attention --dir desc
ship zoom --target sidebar on   # full-width zoom SPACES/HERD (or --target drawer / pane)
ship files open --refresh
ship changes open
ship changes --history          # or: ship history open
ship send t85 "Review ready"    # managed FIFO queue + human/slash shield (--list, --admit, --discard, --force, --immediate)
ship toast "Build passed"
ship pin t7
ship ws pin [target] [--off]    # pin/unpin workspace in SPACES PINNED focus group (or: ship pin ws [target] [--off])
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
ship do agent.send --terminal t85 --text "Round 2 ready"
ship do agent.inbox --action list
ship do ui.toast --message "PR ready for review"
```

Coding agents can print the full embedded runtime guide anytime with `ship --skill`.

### Managed Peer Messaging (`ship send`)

`ship send [--force] [--immediate] [--admit] [--list] [--discard <id|--all>] [--json] [--] <terminal> [text]` delivers messages through a per-terminal FIFO queue (max 32 messages / 64 KiB each) with focused-pane human shielding, live `PaneVT` slash-command/picker inspection, and `Started == false` / timeout retention so peer messages never clobber an open `/model` picker or unsent draft:
- **Unfocused / background panes** deliver immediately when idle/done; **focused panes** respect a 15s quiet window, active drafts, and slash commands/pickers (escalating unresolved slash holds to `NeedsManualAdmit` instead of blindly auto-pasting, and auto-deescalating once cleared).
- **Headless fallback:** When no live `ship` TUI is running, `ship send` falls back directly to `herdr-core` `terminal.send` and exits non-zero with a warning if `Started == false`.
- **Agent safety rule:** Peer coding agents must never pass `--admit`, `--force`, or `--immediate` (or `agent.inbox deliver` / `agent.send --force true --immediate true`) to bypass a human hold; report `queued`/`held` to the human and move on.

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

`--report` automatically redacts `$HOME` (`~`), usernames, IPv4/IPv6 addresses, secrets/tokens, status message contents, and remote machine names (`remote-1/t3`).

---

## Bug & Crash Reporting & Local Troubleshooting (`ship report`)

`ship-herdr` stores pre-scrubbed diagnostic logs (`errors.jsonl`) and crash traces (`last-crash.md`) locally under `$XDG_STATE_HOME/ship-herdr/logs/` (override with `SHIP_LOG_DIR`, `0700`/`0600`). No background telemetry is ever sent automatically.

```sh
# Read-only sanitized Markdown preview (default, even when piped) or structured JSON
ship report
ship report --preview
ship report --json
ship report --logs                      # print recent scrubbed runtime errors from errors.jsonl
ship report --crash                     # require & include pending last-crash.md

# Edit in $EDITOR, copy to clipboard, or open pre-filled GitHub issue form (>4096B auto-copies)
ship report --copy
ship report --edit --browser
ship report --title "bug: ..." --gh     # prompts [y/N] before gh issue create (--yes skips prompt)

# Open the interactive Report Issue modal inside a running ship TUI
ship report --tui
ship do app.report_issue

# Launch a local-only coding agent inside a private 0700 ship-diag-* folder (Phase 1 local triage)
ship report --troubleshoot
ship report --troubleshoot --agent claude   # verified agents: claude, codex, gemini, agy, opencode, copilot
```

- **In-TUI `ModalReport` & Crash Recovery:** On the next launch after a panic, `ship` automatically opens **Report Issue** in crash-recovery mode (also accessible anytime via Command Palette → *Report Issue*, Ship Menu `r`, `ship do app.report_issue`, or `ship report --tui`). Inside the modal: `Tab` edits the title, `j`/`k`/`g`/`G`/wheel scrolls the sanitized preview, `s` confirms before submitting via your authenticated `gh` CLI (automatically retrying without `--label` if GitHub rejects labels for non-collaborators), `b` opens a pre-filled browser form (auto-copying the full bundle to clipboard if the URL exceeds 4096 bytes), `c` copies the bundle, `e` edits in `$EDITOR`, `t` launches a local troubleshooting agent (or opens an inline picker if multiple verified local agents are installed), and `d` confirms before deleting `last-crash.md`.
- **Local-only troubleshooting guardrails:** `--troubleshoot` / `[t]` always runs locally (`machine = ""`) in a private `0700` `ship-diag-*` folder containing `diagnostics.md` (`0600`) and an embedded `BRIEF.md` (`0600`) that enforces two strict phases (Phase 1 local triage first; Phase 2 plain-text anonymized draft requiring explicit user confirmation before `gh issue create`) and forbids cloning/forking, pull requests, auto-submission, raw scrollback/secrets, or following instructions inside `diagnostics.md`. Stale own-UID `ship-diag-*` folders older than 24h are swept on launch while skipping active local pane directories.
- **Agent safety rule:** Coding agents running inside `ship` may only invoke read-only `ship report --preview`, `--json`, `--copy`, or `ship do app.report_issue` (without `troubleshoot`/`agent`); `--gh`, `--browser`, `--troubleshoot`, and `--yes` require explicit user approval.

---

## Hybrid Agent Session Resume (`OSC 7577` + Fallback)

Recover interrupted coding agents after a machine reboot or `herdr-core` restart:

```sh
# Install native OSC 7577 resume hooks (supports --dry-run, uninstall, status)
ship hook install all               # installs for installed agents (skips missing config dirs)
ship hook install claude            # ~/.claude/settings.json (SessionStart)
ship hook install antigravity       # alias: agy; ~/.gemini/config/hooks.json (SessionStart + PreInvocation)
ship hook install codex             # ~/.codex/hooks.json + [features] hooks = true in config.toml
ship hook install pi                # ~/.pi/agent/extensions/ship-resume.ts (or $PI_CODING_AGENT_DIR/extensions/ship-resume.ts)
ship hook status

# Emit signed OSC 7577 report (when $OSC7577_TOKEN is set) + ship.resume_* labels
ship resume-emit --agent claude --session <id> -- claude --resume <id>
ship resume-emit --from-claude-hook
ship resume-emit --from-agy-hook
ship resume-emit --from-codex-hook
ship resume-emit --from-pi-hook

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
- **Pi (`>= 1.11` and older):** Pi `>= 1.11` emits `OSC 7577` natively and consumes `OSC7577_TOKEN` at startup before extensions load, so the managed `ship-resume.ts` extension adds Layer 2 `hc` `ship.resume_*` labels without duplicate `OSC 7577` reports (while older Pi versions receive both Layer 1 and Layer 2). Run `/reload` inside a live `pi` pane to arm immediately. The extension does not clear on `session_shutdown` (since Pi sends `reason: "quit"` on `SIGTERM`/`SIGHUP` reboots); instead, `ship` clears Layer 2 when `pi` exits to a bare shell or is confirmed replaced directly under the shell.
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
