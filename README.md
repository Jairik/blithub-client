<img src="assets/icon.svg" width="64" height="64" alt="">

# BLithub-Client

A native GitHub browser/desktop client written in 100% [Blood](https://github.com/anomalyco/blood) using `pkg/ui` and the GitHub CLI (`gh`) GraphQL API.

![BLithub-Client screenshot](assets/screenshot.png)

## Features

- Side-by-side **Issues**, **Pull Requests**, and **Projects** panels with draggable split dividers and persisted layout.
- Responsive **top bar** with a full-width search row, an auto-loading `owner/repo` field (press Enter to load, no Load button), compact `×` clear action, and aligned 28pt controls.
- Rich **Issue rows** with state pills, authors, comments, assignees, and colored label pills (up to 5 + `+N`).
- Rich **PR rows** with draft/CI badges, merge target (`head → base`), green/red `+additions/-deletions` stats, and label pills.
- **Vertical Kanban Projects view** grouped by stage (Backlog, Todo, Ready, In Progress, In Review, Blocked, Done, custom stages, No Status) with collapsible stage headers and item cards.
- **Animated refresh ring**: a circular progress indicator in the toolbar spins while loading and fills as the next poll approaches.
- **Quota runway**: status bar bar + `remaining/limit` + compact ETA (`~20h safe` or `!50m to limit`), plus a full Quota Runway card in Poll Settings with cost/poll and backoff multiplier details.
- Native **multi-window** support: pop any panel or the detail view into its own OS window and dock it back from the window close button or the Dock Back control.
- **24 themes** in a scrollable 2-column picker (Obsidian Mint, Midnight Tokyo, Nord Frost, Gruvbox Warm, GitHub Light, Solarized Light, Catppuccin Mocha, Dracula, Rose Pine, One Dark Pro, Kanagawa Wave, Catppuccin Latte, Linear, Whirl, Forest, Ghostty Dark, Everforest Dark, Ayu Mirage, Monokai Pro, Vesper, Synthwave 84, Poimandres, Solarized Dark, Cyberpunk Noir) with color swatches, active checkmark, and a **Compact / Comfortable density** toggle.
- **Project Picker** with recent projects, directory browsing, `[git]` repo badges, and a remembered last-used workspace directory (`--dir` overrides it on launch).
- Configurable polling presets (Off, 15s, 30s, 60s, 2m, 5m, custom) with focus-aware pausing and **adaptive GraphQL rate-limit backoff** (2x under 20% remaining, 4x under 10%, paused under 5%), plus a live quota HUD.
- **Pause / Resume auto-refresh** button next to the status-bar quota readout, with a paused overlay scrim (`⏸ PAUSED`), paused refresh ring (`||`), and one-click Resume in Poll Settings.
- Background `gh` worker with non-blocking dashboard, PR/issue detail, and project item fetches.
- Headless UI tests, a `--demo` offline mock-data mode for screenshots, and a `--smoke-fetch` CLI mode for verifying the real `gh` GraphQL backend without a display.

## Quick start

```sh
export PATH="/home/jj/.blood/bin:$PATH"

blood pkg lock
blood test
blood build blithub.main -o blithub-client --release

./blithub-client --repo owner/repo
./blithub-client --dir ~/work/my-project
./blithub-client --demo
./blithub-client --smoke-fetch --repo cli/cli
```

`--demo` launches the full UI offline with realistic mock GitHub data (`acme/nebula-engine`) for screenshots and UI exploration. It makes no `gh` calls and never reads or writes your saved config.

On launch, BLithub uses the `--dir` workspace if provided, otherwise the last-used workspace directory, otherwise the repository from `--repo` (or the saved repo), and opens the **Project Picker** automatically on a first run with no saved workspace or repo.

`--smoke-fetch` runs one dashboard GraphQL query (open PRs, open issues, projects, rate limit) and prints a summary line:

```text
blithub smoke-fetch repo=cli/cli prs=30 issues=30 projects=0 rate_remaining=4933 rate_limit=5000 cost=2
```

Configuration is stored at `${XDG_CONFIG_HOME:-~/.config}/blithub-client/config.json`.

## Keyboard shortcuts

On macOS use `Cmd`; on Linux `Cmd` maps to `Ctrl`. Press `Cmd/Ctrl+/` (or the toolbar `?` button) for the in-app cheat sheet.

| Shortcut | Action |
| --- | --- |
| `Double-click` | Copy issue or PR number to clipboard |
| `↑` / `↓` | Move selection in the focused panel (loads detail lazily) |
| `Tab` | Cycle focus across docked visible panels |
| `Esc` | Close the active modal, or clear the selected detail |
| `Cmd/Ctrl+R` | Refresh dashboard now |
| `Cmd/Ctrl+O` | Open the Project Picker |
| `Cmd/Ctrl+1` / `2` / `3` | Toggle Issues / Pull Requests / Projects panels |
| `Cmd/Ctrl+Shift+1` / `2` / `3` | Pop out or dock Issues / Pull Requests / Projects |
| `Cmd/Ctrl+Shift+4` | Pop out or dock the Detail panel |
| `Cmd/Ctrl+T` | Cycle to the next theme |
| `Cmd/Ctrl+Shift+T` | Open the theme picker (all 24 themes) |
| `Cmd/Ctrl+P` | Open poll settings |
| `Cmd/Ctrl+Shift+P` | Pause or resume auto-refresh polling |
| `Cmd/Ctrl+D` | Toggle Compact / Comfortable density |
| `Cmd/Ctrl+B` | Open selected PR, issue, or project item in the browser |
| `Cmd/Ctrl+/` | Open the keyboard shortcuts help modal |

## CLI flags

| Flag | Description |
| --- | --- |
| `-R, --repo <owner/repo>` | Repository to show. Defaults to the repository detected from the current directory via `gh repo view`. |
| `-d, --dir <path>` | Working directory for the project (`~` expanded). Saves as the last-used workspace and adds it to recent projects. |
| `-t, --theme <slug>` | Starting theme (24 built-in): `obsidian-mint`, `midnight-tokyo`, `nord-frost`, `gruvbox-warm`, `github-light`, `solarized-light`, `catppuccin-mocha`, `dracula`, `rose-pine`, `one-dark-pro`, `kanagawa-wave`, `catppuccin-latte`, `linear`, `whirl`, `forest`, `ghostty-dark`, `everforest`, `ayu-mirage`, `monokai-pro`, `vesper`, `synthwave-84`, `poimandres`, `solarized-dark`, `cyberpunk-noir`. |
| `-p, --poll <seconds>` | Poll interval in seconds; `0` disables polling; values are clamped to `10..3600`. |
| `-w, --window <view>` | Start with a view popped out: `issues`, `prs`, `projects`, or `detail`. |
| `--demo` | Launch with built-in mock GitHub data for screenshots and offline UI exploration (no `gh` calls, no config side effects; defaults to the `linear` theme). |
| `--smoke-fetch` | Fetch the dashboard once via `gh api graphql`, print the summary line, and exit (`0` ok / `1` error). |
| `-h, --help` | Print usage and exit. |

`--flag=value` forms (`--repo=owner/repo`, `--dir=/path/to/project`, `--theme=nord-frost`, `--poll=60`, `--window=issues`) are also accepted.

## Linux requirements for native windows

Native GPU windows on Linux require:

- The **wgpu-native v29** C headers (`webgpu/webgpu.h`, `webgpu/wgpu.h`) and library (`libwgpu_native.so`) available to Clang (see `pkg/ui/README.md` for the `BLOOD_CC` wrapper setup), and
- A running **Wayland or X11 display** (`WAYLAND_DISPLAY` or `DISPLAY`).

Without these, the app prints a clear error explaining the missing display/renderer and exits with status `2`. `blithub-client --help`, `blithub-client --smoke-fetch`, and the headless UI tests do not require a GPU or display.
