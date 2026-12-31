```
 ██████╗ ██████╗  ██████╗ ██╗   ██╗███████╗
██╔════╝ ██╔══██╗██╔═══██╗██║   ██║██╔════╝
██║  ███╗██████╔╝██║   ██║██║   ██║█████╗
██║   ██║██╔══██╗██║   ██║╚██╗ ██╔╝██╔══╝
╚██████╔╝██║  ██║╚██████╔╝ ╚████╔╝ ███████╗
 ╚═════╝ ╚═╝  ╚═╝ ╚═════╝   ╚═══╝  ╚══════╝
```

**Centralized git worktrees with tmux.**

Every branch gets its own directory under `~/.grove/worktrees/<repo>/<branch>` and
its own tmux window with a coding agent and an editor already open there.

Requires bash 3.2+, git 2.9+, tmux 3.0+.

## Install

```bash
curl -o ~/.local/bin/grove https://raw.githubusercontent.com/AngeloParrinello/grove/v1.0.0/grove
chmod +x ~/.local/bin/grove
```

## Use

```bash
cd ~/projects/zio-blocks     # any ordinary clone
grove                        # list worktrees
grove feature-auth           # create worktree + branch + tmux window
grove main                   # opens the primary clone itself
grove rm feature-auth        # tear it all down
cd "$(grove path fix/schema)"
```

If a branch is already checked out in some worktree, grove opens that one;
otherwise it creates one, forking from `origin/HEAD`, or from `--from <ref>` (re-running is idempotent).

## Commands

```
grove                          List this repo's worktrees
grove <branch>                 Create (if needed) and open a worktree
grove <branch> --from <ref>    Same, forking the new branch from <ref>
grove list                     Same as bare grove
grove rm <branch> [--force]    Remove worktree, branch, and window
grove path <branch>            Print a worktree's path
grove --version                Print version
grove --test                   Run the built-in test suite
```

`rm` refuses to run on a dirty worktree or an open window unless `--force`, and
never removes your primary clone.

## Environment

| Env var | Purpose | Default |
|---------|---------|---------|
| `GROVE_HOME` | Worktree root | `$HOME/.grove` |
| `GROVE_SESSION` | tmux session name | `grove` |
| `GROVE_EDITOR` | Editor command | `idea` |
| `CODING_AGENT` | Agent command | first found of `opencode`, `claude`, `codex`, `amp`, `aider`, `goose`, `gemini` |
| `GROVE_MUX` | Backend: `tmux` or `rex` | `tmux` |
| `GROVE_REX_SESSION` | Rex session for new windows (rex backend) | Rex default |
| `GROVE_CONFIG` | Config file path | `$XDG_CONFIG_HOME/grove/config` |

## Config

Optional bash file, sourced on every run. Set `GROVE_PANES` to lay out the
window. Each entry is `<split>|<command>`; `split` is `right` or `below`, and
each pane splits the previous one. The first entry's split is ignored.

```bash
# ~/.config/grove/config
GROVE_MUX=rex
GROVE_PANES=(
  "right|claude"
  "right|goland ."
  "below|hunk diff"
)
```

Without `GROVE_PANES`: agent left, editor right, as before.

## License

MIT — see [LICENSE](LICENSE).
