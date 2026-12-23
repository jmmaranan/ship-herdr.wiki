# Agent Board & HERD Triage

Supervise multiple parallel coding agents without losing track of prompts, errors, or long-running turns.

---

## Agent Board View (`prefix+i`)

Press **`prefix+i`** (or click the status-bar unread alert badge) to open the Kanban **Agent Board View**, organizing live agents into 4 columns:

1. **Needs You** (`blocked` / `error`) — agents waiting on approval or hit an error
2. **Working** — actively running turns with live elapsed timers
3. **Done** — finished turns with unread output
4. **Idle** — quiet agents

On narrow/mobile screens (`< 80` cols), the 4 columns switch to a clean 4-way segmented tab strip.

### Board & HERD Triage Shortcuts

| Key | Action |
| --- | --- |
| `↵` (Enter) | Jump directly to the agent's pane |
| `y` / `n` | Send quick Approve (`y`) / Reject (`n`) to a blocked agent |
| `r` | Open inline Quick Reply prompt (prefills failed `first_message` tasks if any) |
| `R` | **Resume Interrupted Agent** — resumes a pane interrupted by a reboot/restart (Board & Pane Menu; `m` in HERD row actions; `NeedsPick` sibling panes sharing a folder without a session ID never auto-collide; Pane Menu `C` clears saved resume metadata and `hc` `ship.resume_*` labels and is shown only when pending resume) |
| `c` | Interrupt (`hc interrupt`) a working agent |
| `e` | **Settle / Unsettle** — move a finished agent into the collapsible `SHELVED` section |
| `z` | **Snooze** — cycle snooze (`+15m` / `+1h` / until status changes) to suppress alerts (bare `z` stays snooze in both `HERD` and tiled/modal `Board`; `prefix+z` zooms everywhere) |
| `S` / `a` | Toggle Shelved view / All agents in Board View |
| `/` | Live search / filter across all 4 columns (name, program, terminal ID, workspace, tab, status, message); `Enter`/`↓` focuses results, first `Esc` clears filter |
| `*` / `p` / `u` | Pin agent (`herdr.pinned`) via `*` in Board/HERD or `p` in HERD; in `SPACES`, `*` / `p` pin the workspace / Toggle read-unread (`herdr.seen`) |

---

## Glanceable Pane & Tab Indicators

- **Live Working Timers:** Active working panes show elapsed time (`42s`, `3m`) in the pane header right badge and in desktop tab pills (tracking the focused working pane or longest-running pane in the tab).
- **Model Tags:** Panes launched with a verified `--model` flag display the model tag in the pane header (`42s · opus · t1`), progressively collapsing on narrow panes so the centered title stays readable.
- **Optional Inactive-Pane Dimming:** Enable `dim_inactive_panes = true` in `config.toml` (or **Settings → Dim inactive panes**) to subtly dim unfocused split panes while keeping `blocked` and `error` panes bright.
- **Core Widgets & Contextual Menus:** Closed core widgets (`Spaces`, `Herd`, `Files`, `Changes`, `Board`) remain a click away via the **`SHIP` quick menu** (hotkeys `2`–`6`, with live `open`/`focus` badges) and the Command Palette, or open any of them as a native tab/split pane (`--widget`). Press **`prefix+.`** anytime to open the contextual `⋮` menu for the focused terminal, widget, or outer dock (including stack actions `[+Stack]`, `[Next]`/`[Prev]`, and `[u Unstack]`, terminal **`K` `+Keep`/`-Keep`** toggle with row `keep` badge, `PendingResume`-only **`C` Clear Resume**, and contextual widget chips for Files/Changes, HERD, and Spaces; outer dock menus add `m` Split/Tabbed, `M` Machines on left dock, `b` Swap, `o` Orient, and `x` Close).
- **Queued Messages Inbox (`prefix+shift+i` & `[✉ N]` badges):** When inbound `ship send` messages are held by active human typing, an open `/model` or slash picker, or a busy agent, clickable **`[✉ N]`** badges appear on pane headers, SPACES/HERD rows, and the bottom status bar. Open **Queued Messages** via `prefix+shift+i`, clicking any `[✉ N]` badge, Command Palette (*Queued messages / pane inbox*), Ship Menu, or Pane Menu (`I`). Inside the modal: `↵`/`d` delivers selected (`D` force-delivers if an active slash prompt/picker is still open), `a` delivers all for the pane (`A` force-delivers all), `c` copies the message text, `x` discards, and `f` toggles pane/all filtering.

---

## Mobile Navigation & Ship Menu

On narrow/phone viewports (`< 80` cols):
- The top bar shows `[«] [‹] [Active Tab ▾] [›] [+] [»]` (no top-left hamburger clutter).
- The bottom navigation bar gives thumb access to **`Ship ▴`**, **`Spaces`**, **`Herd`**, **`Files`**, and **`Changes`**.
- **Re-tapping `Ship ▴`** while already on `Ship` opens the bottom-anchored **Ship Menu** with quick touch access to **Agent Board**, **Git Worktrees**, **Command Palette**, **Copy / Search**, **Settings & Theme**, **Check Updates**, **Detach Session** (with confirmation), **Report Issue**, and **Queued Inbox** (with `[✉ N]` badge when messages are held).
- Every dialog places its dismiss button (`Close` on mobile, `esc Close` on desktop; `Cancel` on rename/input dialogs) consistently in the lower-right footer bar.
