# claude-tabs

Reopen your [Claude Code](https://claude.com/claude-code) sessions after a reboot, one terminal tab each.

A launchd job saves the list of running Claude Code sessions every few minutes. After a reboot (planned or forced), one command reopens them, a tab per session, each running `claude --resume <id>` in the folder the session started in.

## Requirements

- macOS (the background job uses launchd)
- A terminal from the table below, or tmux
- jq (ships with recent macOS; otherwise `brew install jq`)
- zsh
- Claude Code

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/shaneg-bot/claude-tabs/main/claude-tabs -o ~/.local/bin/claude-tabs
chmod +x ~/.local/bin/claude-tabs
claude-tabs install
```

Any folder on your `PATH` works in place of `~/.local/bin`. `install` records the script's location and your current `PATH` in the job, so run it from the shell you normally use, and run it again if you move the script.

The default interval is 5 minutes. To change it: `CLAUDE_TABS_INTERVAL=120 claude-tabs install`.

## Use

```sh
claude-tabs restore    # after a reboot: reopen everything
claude-tabs restore --terminal tmux   # pick the terminal yourself
claude-tabs show       # what is saved
claude-tabs snapshot   # save now
claude-tabs uninstall  # stop the job (the saved list stays)
```

## Terminals

`restore` uses the terminal you run it from. Pick another with `--terminal <name>`, or set `CLAUDE_TABS_TERMINAL=<name>` in your shell profile.

| Name | Terminal | What you get | Tested |
|---|---|---|---|
| `kitty` | kitty | New window, a tab per session ([session file](https://sw.kovidgoyal.net/kitty/overview/#startup-sessions)) | Yes |
| `iterm` | iTerm2 | New window, a tab per session (AppleScript) | Yes |
| `terminal` | Terminal.app | A window per session: Terminal.app can't open tabs from a script | Yes |
| `wezterm` | WezTerm | New window, a tab per session (`wezterm cli spawn`) | No |
| `tmux` | any | A `claude-tabs` tmux session with a window per session; attaches, or switches to it if you are already in tmux | Yes |
| `print` | any | Prints a `cd … && claude --resume …` line per session to paste | Yes |

Inside tmux, `tmux` is the default. In a terminal not listed (Ghostty, Alacritty, Warp, …), `restore` uses `tmux` when it is installed and `print` otherwise.

The first `iterm` or `terminal` restore triggers a macOS prompt to let your shell control that app (System Settings → Privacy & Security → Automation). Tab titles come from Claude Code once it starts.

## How it works

Each running Claude Code process writes a small file to `~/.claude/sessions/` with its session id, starting folder and name. `snapshot` keeps the ones whose process is still alive, drops duplicates (two processes on the same conversation are restored once), and writes them to `~/.claude/tabs-snapshot/sessions.json`. An empty result, such as right after a reboot, never overwrites the last save.

`restore` opens a tab per saved session that runs `claude --resume <id>` in the session's folder, through your `$SHELL` so your usual `PATH` applies. When you quit Claude in a tab, you are left at a shell in that folder.

`CLAUDE_CONFIG_DIR` is honored if you set it.

## Caveat

`~/.claude/sessions/` is an internal Claude Code file, not a documented interface. A Claude Code update can change or remove it. When a file can't be read in the expected shape, `snapshot` exits with an error (logged to `~/.claude/tabs-snapshot/launchd.err` when run by the job) and keeps the last good save rather than overwriting it.

## License

MIT
