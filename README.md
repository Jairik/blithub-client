<img src="assets/icon.svg" width="64" height="64" alt="">

# BLithub-Client

A native GitHub browser/desktop client written in 100% [Blood](https://github.com/anomalyco/blood) using `pkg/ui` and the GitHub CLI (`gh`) GraphQL API.

## Features

- Side-by-side **Issues**, **Pull Requests**, and **Projects** panels with draggable split dividers and persisted layout.
- Native **multi-window** support: pop any panel or the detail view into its own OS window and dock it back from the window close button or the Dock Back control.
- **6 themes** (Obsidian Mint, Midnight Tokyo, Nord Frost, Gruvbox Warm, GitHub Light, Solarized Light) with a **Compact / Comfortable density** toggle.
- Configurable polling presets (Off, 15s, 30s, 60s, 2m, 5m, custom) with focus-aware pausing and **adaptive GraphQL rate-limit backoff** (2x under 20% remaining, 4x under 10%, paused under 5%), plus a live quota HUD.
- Background `gh` worker with non-blocking dashboard, PR/issue detail, and project item fetches.
- Headless UI tests and a `--smoke-fetch` CLI mode for verifying the real `gh` GraphQL backend without a display.

## Quick start

```sh
export PATH="/home/jj/.blood/bin:$PATH"

blood pkg lock
blood test
blood build blithub.main -o blithub-client --release

./blithub-client --repo owner/repo
./blithub-client --smoke-fetch --repo cli/cli
```

`--smoke-fetch` runs one dashboard GraphQL query (open PRs, open issues, projects, rate limit) and prints a summary line:

```text
blithub smoke-fetch repo=cli/cli prs=30 issues=30 projects=0 rate_remaining=4933 rate_limit=5000 cost=2
```

Configuration is stored at `${XDG_CONFIG_HOME:-~/.config}/blithub-client/config.json`.

## Keyboard shortcuts

On macOS use `Cmd`; on Linux `ui.Mods { cmd: true }` maps to `Ctrl`.

| Shortcut | Action |
| --- | --- |
| `Cmd/Ctrl+R` | Refresh dashboard now |
| `Cmd/Ctrl+1` | Toggle Issues panel |
| `Cmd/Ctrl+2` | Toggle Pull Requests panel |
| `Cmd/Ctrl+3` | Toggle Projects panel |
| `Cmd/Ctrl+T` | Cycle to the next theme |
| `Cmd/Ctrl+P` | Open poll settings |
| `Esc` | Close the active modal, or clear the selected detail |

## CLI flags

| Flag | Description |
| --- | --- |
| `-R, --repo <owner/repo>` | Repository to show. Defaults to the repository detected from the current directory via `gh repo view`. |
| `-t, --theme <slug>` | Starting theme: `obsidian-mint`, `midnight-tokyo`, `nord-frost`, `gruvbox-warm`, `github-light`, `solarized-light`. |
| `-p, --poll <seconds>` | Poll interval in seconds; `0` disables polling; values are clamped to `10..3600`. |
| `-w, --window <view>` | Start with a view popped out: `issues`, `prs`, `projects`, or `detail`. |
| `--smoke-fetch` | Fetch the dashboard once via `gh api graphql`, print the summary line, and exit (`0` ok / `1` error). |
| `-h, --help` | Print usage and exit. |

`--flag=value` forms (`--repo=owner/repo`, `--theme=nord-frost`, `--poll=60`, `--window=issues`) are also accepted.

## Linux requirements for native windows

Native GPU windows on Linux require:

- The **wgpu-native v29** C headers (`webgpu/webgpu.h`, `webgpu/wgpu.h`) and library (`libwgpu_native.so`) available to Clang (see `pkg/ui/README.md` for the `BLOOD_CC` wrapper setup), and
- A running **Wayland or X11 display** (`WAYLAND_DISPLAY` or `DISPLAY`).

Without these, the app prints a clear error explaining the missing display/renderer and exits with status `2`. `blithub-client --help`, `blithub-client --smoke-fetch`, and the headless UI tests do not require a GPU or display.
