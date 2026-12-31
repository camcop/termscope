# termscope

![termscope cover](./assets/cover.png)




[![CI](https://github.com/iurysza/termscope/actions/workflows/ci.yml/badge.svg)](https://github.com/iurysza/termscope/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![herdr 0.7.4+](https://img.shields.io/badge/herdr-0.7.4%2B-8a2be2)
![platforms: macOS • Linux](https://img.shields.io/badge/platforms-macOS%20%E2%80%A2%20Linux-informational)

Open the files and links your agent just mentioned.

`termscope` turns terminal output into a jump list. It reads the visible
terminal viewport of every pane in the current window/tab, finds real files and
URLs, then opens the selected target beside the conversation you were already
reading.

```text
visible terminal viewport
        │
        ▼
Ctrl-Shift-A  →  pick a visible file  →  nvim opens src/main.py:42
Ctrl-E        →  pick a visible link  →  browser opens it
```

## Demo

https://github.com/user-attachments/assets/12447931-8fa4-441c-a406-a0abc40930ed


## Why

Agents constantly mention files: stack traces, changed tests, docs, configs,
links, PRs. `termscope` lets you keep up without doing the little dance:
select text, copy, cd, paste, fix the path, add the line number.

If it's visible in the window and exists in the repo, you can jump to it.

Termscope stays conservative:

- scans only the visible text of the current window's panes
- verifies paths against the repo/worktree on disk
- preserves `file:line` targets
- falls back to a full repo picker when no visible file matches
- uses a session-modal Herdr popup, leaving the tiled pane layout untouched

## Requirements

You must already have these on `PATH`. Plugin install does not install them.

- `python3` 3.11+ (the plugin and shebang call `python3`, not `python`)
- [`fd`](https://github.com/sharkdp/fd) as the `fd` binary. Debian/Ubuntu `apt install fd-find` ships `fdfind`; symlink it to `fd` (a shell alias is not enough).
- `nvim` for the default file-open action
- a URL/default-app opener: `open` on macOS, `xdg-open` on Linux, `wslview` on WSL

Host — pick one:

- [Herdr](https://herdr.dev) `>= 0.7.4` for the plugin
- tmux for the standalone `termscope` script

Picker UI:

- [Television](https://alexpasmantier.github.io/television/) `>= 0.15` (`tv`). `herdr plugin install` and `./scripts/install-dependencies.sh` install or upgrade it through Homebrew when needed. Herdr popups often omit Homebrew from `PATH`; Termscope records the absolute `tv` path at install and also looks in `/opt/homebrew/bin` and `/usr/local/bin`.
- [Homebrew](https://brew.sh) only if `tv` is missing or older than `0.15`. The installer never installs Homebrew; without it, and without a new enough `tv`, install aborts before the plugin is registered.
- [`bat`](https://github.com/sharkdp/bat) optional for syntax-highlighted file previews

Native Windows is not claimed. WSL may work through `wslview` when your WSL
environment provides it.

## Install

### Herdr plugin

```bash
herdr plugin install iurysza/termscope
```

Pin a release tag with `--ref vX.Y.Z`.

Herdr clones the repo, then runs `scripts/install-dependencies.sh` before
registering the plugin. That script:

1. exits 0 if `tv` already reports Television 0.15+
2. otherwise `brew install` / `brew upgrade` the `television` formula
3. writes the absolute `tv` path to `$XDG_CONFIG_HOME/termscope/television.path` (`~/.config/termscope/television.path` when `XDG_CONFIG_HOME` is unset)
4. exits 1 (plugin not registered) if Homebrew is missing or `tv` is still too old

It finds `tv` and `brew` on `PATH` and in `/opt/homebrew/bin` and
`/usr/local/bin`, so a Herdr install that omits Homebrew from `PATH` still
works. It does not install `python3`, `fd`, `nvim`, `bat`, or Homebrew.

Confirm the actions exist:

```bash
herdr plugin action list --plugin termscope
```

You should see `open` and `open-links`. The install does not bind keys; add the
bindings below and reload config.

### Local Herdr checkout

`herdr plugin link` skips install-time build commands, so provision Television
yourself:

```bash
git clone https://github.com/iurysza/termscope.git
cd termscope
./scripts/install-dependencies.sh
herdr plugin link "$PWD"
herdr plugin action list --plugin termscope
```

### tmux

Clone this repo, run `./scripts/install-dependencies.sh` (or install Television
0.15+ another way), and keep `python3`, `fd`, and `nvim` on `PATH`. Point tmux
at the `termscope` script in that clone — see [tmux usage](#tmux-usage).

## Bind keys in Herdr

Herdr plugins register actions; keybindings still live in your
`~/.config/herdr/config.toml`.

```toml
[[keys.command]]
key = "ctrl+shift+a"
type = "plugin_action"
command = "termscope.open"
description = "visible-screen file picker"

[[keys.command]]
key = "ctrl+e"
type = "plugin_action"
command = "termscope.open-links"
description = "visible-screen link picker"

[[keys.command]]
key = "prefix+shift+o"
type = "plugin_action"
command = "termscope.last-reply"
description = "open the agent's last reply in nvim"
```

Reload config:

```bash
herdr server reload-config
```

## Use it

`termscope.open` captures the **visible** text of every pane in the current
Herdr tab or tmux window, indexes the git worktree with `fd` (pane cwd if git
is missing or you are not in a repo), and opens a Television popup of matching
paths plus any visible `http://` / `https://` URLs.

- A path is listed only if it exists on disk in that tree. `file:line` is kept
  and passed to Neovim as `nvim +line path`.
- Only text that looks like a path counts. Plain words don't match files:
  `report` in a sentence doesn't list `report.md`. Write `` `README` `` in
  backticks, or on its own line, to match `README.md`.
- A bare file name such as `main.py:12` matches only when exactly one file of
  that name exists in the repo.
- Mentioning `docs/setup/guide.md` lists that file, not its parent folders.
- Results keep the order they appear on screen.
- If no visible file matches, the picker falls back to the full repo listing
  (visible URLs stay first). Indexing `$HOME` is skipped.
- `termscope.open-links` lists URLs, plus issue and PR refs: `#12`,
  `repo#12` and `owner/repo#12`. In a Claude Code or pi pane (Herdr), a ref
  the agent's transcript ties to a repo, through a full issue/PR URL or an
  `owner/repo#12`, opens there: an upstream GitHub PR the agent looked at
  stays a GitHub PR even in a Gitea checkout. Several repos with that number
  are all listed, latest mention first. Any other ref becomes
  `https://<host>/<owner>/<repo>/issues/12`, filled in from the source pane's
  `origin` remote; GitHub, Gitea and Forgejo redirect that URL to the pull
  request when the number is one. An SSH remote's host goes through `ssh -G`,
  and a bare name such as `gitea` is completed by DNS (e.g. Tailscale
  MagicDNS) to the full name the web server's certificate covers.

With the bindings above:

| Key | Action |
| --- | --- |
| `Ctrl-Shift-A` | `termscope.open` — file picker (URLs included after files) |
| `Ctrl-E` | `termscope.open-links` — URL picker |

File picker (Television):

| Key | Action |
| --- | --- |
| `Enter` | Open in a new Neovim split beside the source pane or on a new tab |
| `Ctrl-O` | Open with the default app |
| `Ctrl-Y` | Agent pane: send `/plannotator-annotate <file>`; shell pane: run `plannotator annotate <file>`. With `annotator = "herdr-annotate"` (Herdr only): open the file or folder in herdr-annotate's review pane beside the source pane. With `annotator = "nvim"`: open it as `Enter` does. Each also copies the path |
| `Ctrl-S` | Cycle appearance order / alphabetical sort |

On a URL row, `Enter` / `Ctrl-O` open it with the default opener and `Ctrl-Y`
copies it (`pbcopy` on macOS, `wl-copy` on Wayland, then `xclip` or `xsel`).
When those tools fail, or when there is no display, Ctrl-Y writes OSC 52
(`ESC ] 52 ; c ; <base64> BEL`) to the controlling terminal, `/dev/tty`.
Inside tmux the sequence is wrapped for passthrough. The picker shows
"Link sent to terminal clipboard" for that write, because the terminal
cannot confirm it. A refused copy, including a payload over 100 KB of
base64 or an unwritable `/dev/tty`, shows "Could not copy link to clipboard".

Link picker:

| Key | Action |
| --- | --- |
| `Enter` | Open URL with the default opener |
| `Ctrl-E` | Open the URL in a new Neovim split, for a `BufReadCmd` there to render (e.g. an issue view) |
| `Ctrl-Y` | Copy URL, or send OSC 52 to the terminal |
| `Ctrl-S` | Cycle appearance order / alphabetical sort |

In Rex, a link shown only as a title is listed too, as the title followed by its
address, and you can search for either. Claude Code writes Markdown links this
way. Rex keeps the address the program sent, so nothing is guessed.

### Files the agent touched

`termscope files` lists the files the tab's agent read, wrote or edited, the
latest first, then every file in the repo. Type to search all of them. Unlike
`pick` it doesn't read the screen, so a file that has scrolled away is still
there. Keys are the same as in the file picker.

Files come from the agent's session transcript (Claude Code, pi or Codex) and
from git: what isn't committed, or was committed since the session began. Edits
an agent makes in a shell are found that way, in other repos the session names
too. Without an agent in the tab it lists uncommitted files, then the repo.
There is no Herdr action for it: herdr-nvim's `pick-file` does the same there.

### Copy a code block from an earlier reply

`termscope blocks` lists the code blocks in the replies of the tab's agent, the
latest reply first, with their age and a preview. `Enter` (or `Ctrl-Y`) copies
one. Type to search their whole text.

Blocks come from the agent's session transcript (Claude Code, pi or Codex), so a
copied command has no indent from the agent's screen and no line break where it
wrapped. There is no newline at the end, so pasting into a shell doesn't run the
last line. A block the agent wrote twice is listed once. The clipboard is reached
as in [the link picker](#use-it). Herdr and Rex only, as for the last reply; there
is no Herdr action for it yet.

### The agent's last reply

`termscope.last-reply` saves the agent's latest message to a Markdown file and
opens it in nvim like a picked file, so with `open_target = "sidebar"` you can
comment on it there with herdr-nvim. It reads the agent's own session transcript
(Claude Code, pi or Codex), not the screen, so the Markdown is as the agent wrote
it and a reply longer than the screen is complete. While the agent is working you
get its latest message so far.

It takes the focused pane's agent. From any other pane, such as the sidebar, it
takes the agent in the tab that wrote last. The files are in
`~/.cache/termscope/replies/`, one per reply; the newest 50 are kept. Herdr and
Rex only: tmux doesn't say which session a pane's agent has.

## tmux usage

After the [tmux install](#tmux) steps, set `@termscope` to the absolute path of
the `termscope` script in your clone (not the repo directory).

```tmux
set -g @termscope "/path/to/termscope/termscope"

bind-key -n C-S-a run-shell "tmux display-popup -E -w 80% -h 60% '#{@termscope} pick --pane-path #{q:pane_current_path} --pane-id #{q:pane_id}'"
bind-key -n C-e run-shell "tmux display-popup -E -w 80% -h 60% '#{@termscope} links --pane-path #{q:pane_current_path} --pane-id #{q:pane_id}'"

bind-key -T copy-mode-vi C-S-a run-shell "tmux display-popup -E -w 80% -h 60% '#{@termscope} pick --pane-path #{q:pane_current_path} --pane-id #{q:pane_id}'"
bind-key -T copy-mode-vi C-e run-shell "tmux display-popup -E -w 80% -h 60% '#{@termscope} links --pane-path #{q:pane_current_path} --pane-id #{q:pane_id}'"

bind-key -T copy-mode-vi 'o' send -F -X copy-pipe-and-cancel "#{@termscope} open --mode nvim --pane-path #{q:pane_current_path} --pane-id #{q:pane_id}"
bind-key -T copy-mode-vi 'O' send -F -X copy-pipe-and-cancel "#{@termscope} open --mode default --pane-path #{q:pane_current_path} --pane-id #{q:pane_id}"
bind-key -T copy-mode-vi P run-shell "tmux display-popup -E -w 80% -h 60% '#{@termscope} pick --pane-path #{q:pane_current_path} --pane-id #{q:pane_id}'"
```

In tmux copy-mode these bindings preserve the scrolled viewport instead of
jumping back to the live bottom of the pane. Reload tmux config after editing
(`tmux source-file ~/.tmux.conf`, or your config path).

The script also accepts `--multiplexer tmux|herdr|rex|auto` (default `auto`).

## Rex usage

In [Rex](https://www.superlogical.com/rex), a custom action in `init.lua` opens
the picker in a floating layer over the tab. Pass the focused block as
`--pane-id`; `auto` picks the Rex backend from its `block:` prefix. The picker
reads the visible screen of every pane in that block's tab.

```lua
rex.action{
  name = "termscope",
  title = "termscope",
  args = { links = "boolean?" },
  run = function(ctx, args)
    local cwd = rex.block.call("com.superlogical.terminal", "process",
      { block_id = ctx.block_id }).foreground.cwd
    rex.session.new_layer{
      bounds = { 0.1, 0.1, 0.8, 0.8 }, focus = true,
      layout = { block = { flavor = "com.superlogical.terminal.shell", options = {
        command = { "python3", "/path/to/termscope/termscope", args.links and "links" or "pick",
          "--pane-path", cwd, "--pane-id", ctx.block_id },
        cwd = cwd,
      } } },
    }
  end,
}
rex.bind("ctrl+space>space", "termscope")
rex.bind("ctrl+space>u", "termscope", { links = true })
```

Files open in an nvim split beside the source pane (`open_target = "tab"`: a
new tab). With `open_target = "sidebar"`, termscope runs the config's
`nvim_sidebar` action (`rex do nvim_sidebar mode=show block=... file=...
line=...`) to open the file in the tab's sidebar nvim, and falls back to a
split without it. `last-reply` in place of `pick` opens the agent's last reply
(see [The agent's last reply](#the-agents-last-reply)). Set `HERDR_PLUGIN_CONFIG_DIR` in the layer's `env` to the
folder holding `config.toml` for those settings. Ctrl-Y (annotate) isn't
available in Rex, except with `annotator = "nvim"`, which makes it open the file
as Enter does and copy its path.

Links, and files opened with Ctrl-O, go to the program in `$BROWSER` when that is
`rex-open`, as Rex sets it: they open on the computer the Rex app runs on, also from
a host you reach over ssh or as a Rex host.

`files` in place of `pick` opens the picker of
[files the agent touched](#files-the-agent-touched), and `blocks` the one of
[code blocks](#copy-a-code-block-from-an-earlier-reply). Without a code block to
show, or when the copy fails, `blocks` prints why and exits 1: keep the layer
open a moment then (`|| sleep 3`).

## Configuration

When running as a Herdr plugin, Termscope reads settings from
`config.toml` in the plugin config directory, which
`herdr plugin config-dir termscope` prints. If the file is missing, Termscope
uses the defaults below.

| Setting | Values | Default | Purpose |
| --- | --- | --- | --- |
| `open_target` | `split`, `tab`, `popup`, `sidebar` | `split` | `split` opens the file beside the source pane; `tab` opens it in a new tab; `popup` opens it inside the picker popup, which closes when nvim exits; `sidebar` opens it in the tab's [herdr-nvim](https://github.com/ChmaraX/herdr-nvim) sidebar (Herdr only), folders included, falling back to `split` for URLs or when herdr-nvim is not installed. |
| `close_on_exit` | `true`, `false` | `false` | `true` launches nvim with `exec`, so the pane closes when nvim exits. |
| `annotator` | `plannotator`, `herdr-annotate`, `nvim` | `plannotator` | What `Ctrl-Y` opens. `plannotator` sends `/plannotator-annotate` to an agent pane (needs Plannotator's agent integration). `herdr-annotate` opens [herdr-annotate](https://github.com/plannotator/herdr-annotate)'s terminal review pane (needs that plugin); its Send delivers the review to the source pane's agent, and folders work too. `nvim` makes `Ctrl-Y` do what `Enter` does, so with `open_target = "sidebar"` the file opens in the herdr-nvim sidebar. |

```toml
open_target = "tab"
close_on_exit = true
```

| Environment variable | Purpose |
| --- | --- |
| `TERMSCOPE_TV` | Absolute Television binary. Set by the Herdr wrapper when the installer recorded a path or Homebrew `tv` exists off `PATH`. |
| `TERMSCOPE_OPENER` | Override default opener, e.g. `open -a Zen` or `open -a Firefox` |
| `TERMSCOPE_SORT` | Default sort: `appearance` (default) or `alpha` |
| `TERMSCOPE_FORGE_REFS` | `0` leaves issue and PR refs (`#12`, `owner/repo#12`) out of the link picker. Default: on |
| `TERMSCOPE_AGENT_TRANSCRIPTS` | `0` stops Termscope reading Claude Code, pi and Codex transcripts, which it uses to rejoin URLs and paths those agents wrapped, to find files they name by a short path, and to tell which repo an issue/PR ref belongs to (Herdr only). Default: on |
| `BAT_THEME` | `bat` theme for file previews. Default: `ansi`, the terminal's own colors, so text stays readable on light and dark themes |
| `TERMSCOPE_LOG` | JSON event log path. Default: `$XDG_CACHE_HOME/termscope/termscope.log` (`~/.cache/...` if unset) |
| `TERMSCOPE_DEBUG_DIR` | Directory for per-run debug dumps (unset = off) |

Examples:

```bash
export TERMSCOPE_OPENER='open -a Zen'
export TERMSCOPE_SORT=alpha
```

Put these in the environment of the Herdr server / tmux session that launches
the picker, not only an unrelated interactive shell.

## Dry run / debug

`scan` prints JSON of visible **file** candidates (no URLs, no Television). It
needs a real pane id:

```bash
# inside a Herdr pane
./termscope scan --pane-path "$PWD" --pane-id "$HERDR_PANE_ID" --multiplexer herdr

# tmux
./termscope scan --pane-path "$PWD" --pane-id "$(tmux display-message -p '#{pane_id}')" --multiplexer tmux
```

Enable debug dumps:

```bash
export TERMSCOPE_DEBUG_DIR=/tmp/termscope-debug
```

Each run writes the captured screen, indexed files, candidates, picker result,
and final selection decision.

## How it works

Herdr plugin actions run without a TTY, so `termscope.open` first opens an
`80% × 60%` session-modal popup. The popup inherits the source pane id/cwd and
an absolute Television path when Homebrew `tv` is off the popup `PATH`. It
captures visible text from every pane in the tab with
`herdr pane read --source recent-unwrapped --lines <viewport rows>`, so paths
the terminal soft-wrapped across rows come back whole (a pane scrolled into its
history uses `--source visible`). Coding agents with their own TUI, such as
Claude Code and pi, break long lines themselves, so for a pane Herdr or Rex
reports as running Claude Code, pi or Codex, Termscope reads the end of that
session's transcript and rejoins two rows when the URL or path cut at the end of
one, plus the start of the next, appears unbroken in the transcript. It then
scans the repo with `fd` and runs Television.

Agents also write short paths for files outside the pane's directory. A path
that isn't found there is tried from the folder that holds the repo, then as the
end of a single path in the repo, then against the full paths in the agent's
transcript, the latest first.

Two bundled channels let `Ctrl-S` cycle between
appearance and alphabetical order. File previews use `bat` when available and a
built-in text preview otherwise.

When you choose a file, Termscope opens a split beside the source pane, or a
new tab with `open_target = "tab"`, and runs `nvim +line path` in it. With
`close_on_exit = true`, Termscope launches nvim with `exec`, so the pane closes
when nvim exits. With `open_target = "popup"`, nvim replaces the picker inside
its popup, and the popup closes when nvim exits; the pane layout stays as it was. With
`open_target = "sidebar"`, the file opens in the source tab's herdr-nvim sidebar
(opened if needed) at the line, in the same persistent nvim as herdr-nvim's own picker and
Ctrl+click, so its annotations collect in one place. A folder opens in that same nvim, which shows it with
whatever its config uses for directories (a file manager plugin, netrw). For URLs, it uses the default opener unless `TERMSCOPE_OPENER`
is set.

## Project documentation

- [Publishing and releases](docs/publishing.md)
- [Changelog](CHANGELOG.md)

## Development

```bash
python3 -m py_compile termscope termscope_herdr.py
python3 -m unittest discover -s tests
herdr plugin link "$PWD"
herdr plugin action invoke termscope.open
```

There is no package manager. `herdr plugin install` clones the repo, reads
`herdr-plugin.toml`, and runs `scripts/install-dependencies.sh`. `plugin link`
does not run that script.

## License

[MIT](LICENSE) © iury souza
