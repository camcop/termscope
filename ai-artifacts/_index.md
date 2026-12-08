# ai-artifacts

How-the-project-works docs for agents live here. Update them when behavior or architecture changes.

Human-facing sources already in the tree:

- `README.md`
- `docs/` (`docs/publishing.md`)
- `scripts/` (`scripts/install-dependencies.sh`)

Deeper agent docs (context glossaries, ADRs, architecture notes) should grow in this folder when there is a real decision or term to record.

## Clipboard

`copy_to_clipboard` tries `pbcopy` on macOS, `wl-copy` when `WAYLAND_DISPLAY` is set, then `xclip -selection clipboard` and `xsel --clipboard --input` when `DISPLAY` is set. If those fail, or when there is no display, it writes OSC 52 (`ESC ] 52 ; c ; <base64> BEL`) to `/dev/tty`. A set `TMUX` variable wraps that write in a tmux DCS passthrough. Base64 longer than 100 KB is refused. The function returns `"copied"` when a native tool exits 0 and `"sent"` after an OSC 52 write, which the terminal cannot confirm. Ctrl-Y shows "Link copied to clipboard", "Link sent to terminal clipboard", or "Could not copy link to clipboard". Opening a file still proceeds when the path copy fails.

## Pane capture (Herdr)

`HerdrBackend.capture_pane_text` reads every pane in the source pane's tab. `_read_visible` uses `herdr pane read --source recent-unwrapped --lines <viewport_rows>`, which is the visible screen with terminal soft wraps joined; a pane scrolled into history, or a failed read, falls back to `--source visible`.

Agents that draw their own TUI (Claude Code, pi) hard-wrap long lines with a newline and an indent, which no terminal-level unwrap can undo. `_read_pane` therefore looks up the pane's `agent_session` from `herdr pane list`. `agent_transcript_path` maps a Claude session id to `$CLAUDE_CONFIG_DIR/projects/*/<id>.jsonl` (default `~/.claude`), a pi session id to `$PI_CODING_AGENT_DIR/sessions/*/*_<id>.jsonl` (default `~/.pi/agent`), or uses a `kind = "path"` value directly. `read_transcript_text` collects every string from the last 4 MB of that JSONL. `rejoin_agent_wraps` then joins a row to the next when the last token of one (leading brackets/quotes stripped) plus the first token of the next (trailing punctuation stripped) is at least 12 characters, looks like a URL or path (`/`, `\`, `://` or a file extension), and occurs verbatim in the transcript. Joins chain across several rows. Link and path extraction run unchanged on the result. `TERMSCOPE_AGENT_TRANSCRIPTS=0` turns this off. The tmux backend has no session mapping and does not do this.

## Issue and PR refs (link picker)

`cmd_links` passes `extract_visible_links` a resolver from `forge_ref_resolver`. `extract_forge_refs` finds `#N`, `repo#N` and `owner/repo#N` outside URLs (URLs are blanked first, so fragments never match; a ref after a word character, `/`, `.`, `-`, `&` or `#` is skipped). First, `forge_ref_evidence` scans the agent transcripts that `HerdrBackend._read_pane` kept during capture (`agent_transcripts()`, source pane first; empty for tmux or with `TERMSCOPE_AGENT_TRANSCRIPTS=0`) for full issue/PR URLs and `owner/repo#N` refs, building number -> repos, latest mention first within a transcript; a repo seen only as `owner/repo#N` borrows the host of any URL for that repo. A ref with evidence resolves to every matching repo (filtered by the ref's own `repo` / `owner` when given), keeping the URL's host and its `issues` / `pull` / `pulls` segment. Without evidence, on the first such ref, the resolver looks up the source pane's directory (`resolve_source_pane_path`) and its `origin` remote through `forge_remote`: `parse_remote_url` handles https, scp-style and `ssh://` remotes, owner being everything before the last path segment; an SSH host goes through `_web_host` (`ssh -G` hostname, then `getaddrinfo` canonical name for a dotless name). Refs become `https://<host>/<owner>/<repo>/issues/N` and join the URL list on their screen line. Screens without a ref never run git. No remote drops the refs. `TERMSCOPE_FORGE_REFS=0` turns this off. `Ctrl-E` in the link picker passes the selected URL to `open_in_nvim_split` as is.

## Sidebar open target (Herdr)

With `open_target = "sidebar"`, `HerdrBackend.open_in_nvim_split` first tries `_open_in_herdr_nvim_sidebar`, for an existing file only (Ctrl-E URLs and folders go straight to the split). `_herdr_nvim_bin` finds the enabled `chmarax.herdr-nvim` plugin's `plugin_root` through `herdr plugin list --json --plugin chmarax.herdr-nvim` and uses `<root>/bin/herdr-nvim` (`TERMSCOPE_HERDR_NVIM_BIN` overrides). `_pane_location` reads the source pane's `workspace_id` and `tab_id` from `herdr pane list`. herdr-nvim has no public open command, so termscope runs its `open-link` subcommand (the one its Ctrl+click link handler uses) with the environment herdr sets for a click: `HERDR_PLUGIN_CLICKED_URL=<path>[:line]`, `HERDR_PANE_ID`, `HERDR_WORKSPACE_ID`, `HERDR_TAB_ID`, plus Homebrew on `PATH`. That opens the tab's sidebar if needed, loads the file in its nvim daemon at the line and focuses it. It is spawned detached (`start_new_session`) behind `sleep SIDEBAR_OPEN_DELAY` (0.2 s), so it runs after the picker popup has closed: herdr gives focus back to the source pane when the popup closes, which would undo the sidebar focus (herdr-nvim's own picker defers through a detached finisher for the same reason). Its exit status is not seen; a missing plugin, an unlisted pane or a failed spawn falls back to `split`.

## Annotate (Ctrl-Y in the file picker)

`_open_target` with mode `annotate` calls the backend's `send_annotate_command`. A folder is refused ("annotate is for files only") unless `backend.annotates_folders()`. `annotator_setting()` reads `annotator` from the Herdr plugin `config.toml` through `_plugin_config()`, the same loader as `open_settings()`; anything but `herdr-annotate` means `plannotator`. With `plannotator` (and always under tmux) the source pane gets `/plannotator-annotate <path>` when it runs an agent (`SOURCE_PANE_AGENT` unset or non-empty) and `plannotator annotate <path>` otherwise. With `herdr-annotate`, `HerdrBackend._open_herdr_annotate` runs `herdr plugin pane open --plugin annotate --entrypoint doc --placement split --direction right --target-pane <source> --focus --cwd <folder>` with `PLANNOTATOR_TUI_FILE=<path>`, plus `PLANNOTATOR_TUI_DELIVER_TO=<source>` when the pane runs an agent, and `annotates_folders()` is true. A failed open shows a notification naming the plugin to install.
