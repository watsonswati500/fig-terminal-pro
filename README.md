<h1 align="center">Fig Terminal Pro - Multiplexed Shell Workspace for Windows 10/11</h1>

<p align="center"><i>Fig Terminal Pro is a Windows terminal host for splitting, scripting and monitoring multiple shells in one window. This page documents requirements, layout config, keybindings, CLI flags and fixes for operators running long-lived CLI workflows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-06b6d4?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Fig Terminal Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://watsonswati500.github.io/fig-terminal-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#backend-comparison">Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Fig Terminal Pro hosts several shells at once inside a single resizable window and remembers what you had open. The sections below are written for admins and power users who need exact paths, flags and keystrokes rather than a feature tour.

### What It Does

It launches cmd, PowerShell, WSL and Git Bash panes in a tiled or tabbed grid, keeps each session alive across window restarts, and overlays inline autocomplete suggestions drawn from your command history and installed CLI completions.

### Who It Is For

Build engineers, DevOps operators and developers who drive long-running builds, log tails and remote sessions side by side and want a saved, reproducible layout instead of ad-hoc windows.

### What Ships in the Build

The installer deploys the GUI host (`figterm.exe`), the helper binary (`figterm-cli.exe`), a default layout template, shell integration shims for PowerShell and cmd, and a per-user config directory seeded on first run.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 1809 (build 17763) | Windows 11 22H2 or later |
| CPU | Dual-core x64, 1.6 GHz | Quad-core x64, 2.5 GHz+ |
| RAM | 4 GB | 16 GB for 8+ concurrent panes |
| GPU / Display | DirectX 11 capable, 1280x720 | Discrete GPU, 1920x1080 or higher |
| Storage | 250 MB free | 1 GB free for logs and session snapshots |
| Shell backends | PowerShell 5.1 or cmd | PowerShell 7.x, WSL 2, Git Bash |

## Key Features

* **Split Pane Grid** , tiles up to 16 shells in horizontal, vertical or custom-layout arrangements inside one window.
* **Saved Sessions** , serializes working directory, environment and pane layout to a named profile you can relaunch.
* **Inline Autocomplete** , suggests subcommands and flags from history and installed completion scripts as you type.
* **Long-Run Monitor** , tracks exit codes and elapsed time per pane and flags panes that have gone idle or stalled.
* **Command Palette** , exposes every action by name so layouts, splits and profiles are reachable without the mouse.
* **Shell Integration Shims** , injects PowerShell and cmd hooks for cwd tracking and exit-code capture without editing profiles.
* **Session Snapshots** , writes periodic pane state to disk so a crash or reboot restores the prior session on next start.
* **Broadcast Input** , mirrors keystrokes to selected panes to run the same command across several hosts at once.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\FigTermPro\config.toml` | Main user settings: keybinds, theme, default shell, autostart |
| `%APPDATA%\FigTermPro\profiles\` | Saved session and layout profiles, one TOML per profile |
| `%LOCALAPPDATA%\FigTermPro\logs\` | Rotating runtime logs, one file per day |
| `%LOCALAPPDATA%\FigTermPro\cache\` | Completion index cache and history token store |
| `%PROGRAMDATA%\FigTermPro\defaults.toml` | Machine-wide defaults applied before user config |
| `%APPDATA%\FigTermPro\shell\` | Generated PowerShell and cmd integration shims |

| Setting | Default | Notes |
| --- | --- | --- |
| `general.autostart` | `false` | Launch Fig Terminal Pro at login and restore last session |
| `general.update_channel` | `stable` | Accepts `stable`, `beta`, `nightly` |
| `layout.default_profile` | `default` | Profile loaded when no `--profile` flag is passed |
| `input.broadcast_modifier` | `Ctrl+Shift` | Modifier held to mirror keystrokes across selected panes |
| `autocomplete.enabled` | `true` | Toggles inline suggestion overlay |
| `logging.level` | `info` | Accepts `error`, `warn`, `info`, `debug`, `trace` |
| `telemetry.enabled` | `false` | Opt-in anonymous usage counters, off by default |

## Backend Comparison

| Backend | Startup latency | Idle CPU per pane | Autocomplete coverage | When to pick |
| --- | --- | --- | --- | --- |
| cmd.exe | ~40 ms | ~0.3% | Basic, history only | Legacy batch scripts and quick one-liners |
| Windows PowerShell 5.1 | ~350 ms | ~0.8% | Full, module-aware | Existing Windows automation and DSC work |
| PowerShell 7.x | ~180 ms | ~0.9% | Full, predictive IntelliSense | Cross-platform scripts and modern modules |
| WSL 2 (bash/zsh) | ~600 ms | ~1.1% | Full, bash and zsh completions | Linux toolchains and container workflows |
| Git Bash | ~250 ms | ~0.6% | Partial, git-aware | Repo work without full WSL overhead |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| New pane (split right) | `Ctrl+Shift+D` |
| New pane (split down) | `Ctrl+Shift+E` |
| Close active pane | `Ctrl+Shift+W` |
| Next pane | `Ctrl+Tab` |
| Previous pane | `Ctrl+Shift+Tab` |
| Open command palette | `Ctrl+Shift+P` |
| Save current layout as profile | `Ctrl+Shift+S` |
| Toggle broadcast input | `Ctrl+Shift+B` |
| Cycle autocomplete suggestion | `Tab` / `Shift+Tab` |
| Copy selection to clipboard | `Ctrl+Shift+C` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--profile` | `<name>` | Launch the named saved session profile |
| `--layout` | `<spec>` | Apply a layout string such as `2x2` or `h2v1` |
| `--shell` | `<cmd\|pwsh\|wsl\|bash>` | Override the default shell for the first pane |
| `--cwd` | `<path>` | Set the initial working directory for new panes |
| `--no-restore` | none | Skip session snapshot restore and start clean |
| `--log-level` | `<level>` | Override `logging.level` for this run only |
| `--headless-run` | `<command>` | Execute a command in a hidden pane and write output to log |
| `--export-profile` | `<path>` | Write the active profile as TOML to the given path |

```bash
figterm-cli.exe --profile build-watch --layout h2v1 --shell pwsh --cwd C:\src\app --log-level debug
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Generic runtime failure |
| `2` | Invalid flag or malformed layout spec |
| `3` | Profile not found or unreadable |
| `4` | Shell backend failed to start |

## Troubleshooting

### Panes exit immediately after opening

A pane flashes and closes right after creation, usually because the configured shell path is wrong or a profile script aborts.

1. Open the command palette and run `Show Log Folder`.
2. Inspect the newest file in `%LOCALAPPDATA%\FigTermPro\logs\` for the shell spawn error.
3. Confirm `general.default_shell` points to an installed executable, not a stale path.
4. Temporarily launch with `--no-restore --shell cmd` to isolate the profile from the shell.
5. Regenerate shims by deleting `%APPDATA%\FigTermPro\shell\` and restarting.

### Autocomplete overlay does not appear

Typing produces no inline suggestions, or suggestions appear only for one pane.

1. Verify `autocomplete.enabled` is `true` in `config.toml`.
2. Confirm the active pane's shell has its integration shim loaded via `Get-Module -ListAvailable FigTerm`.
3. Run `figterm-cli.exe --headless-run rebuild-cache` to regenerate the completion index.
4. Check `%LOCALAPPDATA%\FigTermPro\cache\` for zero-byte or corrupt index files and delete them.
5. Restart the app so the rebuilt index loads.

### Saved session restores to a blank grid

Reopening Fig Terminal Pro yields empty panes instead of the prior layout and working directories.

1. Open `%APPDATA%\FigTermPro\profiles\` and confirm the profile TOML is non-empty and valid.
2. Launch with `--profile <name> --log-level debug` and read the restore trace in the log.
3. Remove any missing paths referenced by `cwd` entries, since a bad path aborts restore per pane.
4. If the snapshot itself is corrupt, launch once with `--no-restore`, rebuild the layout, then `Ctrl+Shift+S` to overwrite the profile.

### Broadcast input reaches the wrong panes

Keystrokes are sent to panes you did not intend to target.

1. Press `Ctrl+Shift+B` to confirm broadcast mode is actually active before typing.
2. Click inside a single pane to reset the broadcast selection to that pane.
3. Check `input.broadcast_modifier` for a conflict with other tools capturing `Ctrl+Shift`.
4. If you have a macro tool bound to the same chord, rebind it or change the Fig Terminal Pro modifier.

## FAQ

### Can I run Fig Terminal Pro on a machine without administrator rights?

Yes. The per-user installer places binaries under `%LOCALAPPDATA%` and writes config to `%APPDATA%`. A machine-wide install with `%PROGRAMDATA%\FigTermPro\defaults.toml` is the only path that needs elevation.

### How do sessions survive a reboot?

Each pane's working directory, environment and exit-code history are snapshotted on a timer to `%LOCALAPPDATA%\FigTermPro\cache\`. If `general.autostart` is enabled, the saved snapshot is restored at login. Live process state is not preserved, so long-running commands restart on demand.

### Can I share one layout across a team?

Export it with `figterm-cli.exe --export-profile <path>` and commit the resulting TOML. Teammates place the file in `%APPDATA%\FigTermPro\profiles\` and launch with `--profile <name>`. Machine-specific shell paths should be normalized before sharing.

## Notes

Fig Terminal Pro is an independent terminal host. Windows, PowerShell, WSL and Git Bash are trademarks of their respective owners. Behavior of shell integration shims and layout restore can differ across minor releases; consult the changelog bundled with each build.