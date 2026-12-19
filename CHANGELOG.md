# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-19

### Added

- The rows for other programs, such as a floating window or a status bar. `switchboard --rows
  --json` prints them once as a JSON document (`switchboard-rows/1`, described in
  [docs/json.md](docs/json.md)): every saved machine with its state, and every row already in the
  popup's order, with the popup's `done`. `switchboard --watch --json` prints a document per line
  each time the rows change, with the popup's refresh and a heartbeat every 30 seconds, and exits
  when its reader goes away. A line `{"ack": "<row id>"}` on its standard input counts that row as
  seen in the stream. Neither writes the popup's state, and the stream takes no tab as in front
  of you.
- `switchboard --goto <row id>` goes to a row as Enter does, for such a program. On macOS it takes
  the herdr window in Ghostty to that row through the jump, whatever its machine, so the window
  shows it even while it shows another machine, and brings that Ghostty window to the front.
  Without such a window it focuses the row through herdr on its machine. It prints one JSON line
  with what it did, and notes the pick in a `picks` file in the state directory, which the popup
  takes in and the stream reads, so that work does not stay `done`. Only the popup writes
  `recency.json`.
- Outside herdr, these three commands read the popup's config and state from herdr's directories
  for the plugin, so their labels, keys and `done` are the popup's.
- `switchboard --preview <row id>`, the popup's preview command, is documented for such a program
  in [docs/json.md](docs/json.md): the last lines of a row's pane with their colors, as text to
  show. Run outside the popup, it reads the popup's config, like the commands above, and a
  `FZF_PREVIEW_LINES` that is not a number counts as the default instead of failing.

### Fixed

- A `done` that herdr's server reports no longer stays `done` after you saw that work. herdr keeps
  finished work done on the server until something focuses it through its API, and a herdr window
  that attaches again counts it as seen in its own panel, so the popup could show `done` rows that
  herdr's panel did not. Such a row now shows idle once Switchboard knows you saw that work after
  it finished: a window the popup was opened from drew it, the popup opened on its tab, or its tab
  was picked (Enter, `--goto`, or `{"ack": "<row id>"}` on the standard input of
  `--watch --json`). Nothing weaker counts: not the first read of a machine, and not where its
  focus is or has been. The same holds in `--rows --json` and `--watch --json`, and
  `--rows --json` now also reads what `--goto` picked. `recency.json` keeps that evidence in one
  more field per agent; a file from before it loads as it is, with no evidence.

## [0.2.1] - 2026-11-17

### Fixed

- The time the popup waits for its own focus move to show up on another machine, and the time
  within which machines count as read until the last popup closed (the order of changes with no
  time), follow `remote_seconds` and `remote_timeout`, counting the slowest read (ssh, then the
  `herdr --machine` fallback). With a slow link or a long interval, the
  first no longer took the popup's own move for someone leaving the tab, and the second no
  longer split machines that were all being read.
- Each remote read applies the rows picked with Enter before it reads and again before it is
  used, so a read that already shows the tab Enter moved to, even one that was under way when
  you pressed Enter, no longer takes that move for someone leaving the tab.
- `schedule.py` of the demo video removes the partial footage when ffmpeg fails, so new footage is
  never paired with an old `schedule.json`.

## [0.2.0] - 2026-11-16

### Changed

- The cross-machine jump is on by default (`[jump] enabled = true`): Enter on another machine's
  row switches a herdr window running in Ghostty on macOS to that pane. When the jump cannot
  happen (no herdr window in Ghostty on a Mac the server can reach over ssh, herdr keys there
  that differ from `[jump]`'s, or a helper of an older version on that Mac), Enter works as with
  the jump off: it focuses the pane on its machine and the footer says so. If your herdr
  `[keys] prefix` or `goto` are not herdr's defaults, set the same values under `[jump]`.
  **This changes what the plugin does after an update:** each time the popup opens with at least
  one machine saved in herdr, the herdr server looks for the Mac of your window and, when that
  Mac is another machine, connects to it over ssh, in batch mode with the keys it already has, to
  start the helper that types into Ghostty there (finding that Mac can also mean an ssh to an
  address it cannot identify otherwise). See
  [SECURITY.md](SECURITY.md#the-cross-machine-jump-on-by-default) for everything it runs.
  `[jump] enabled = false` turns all of that off.
- The demo's Enter line says that the demo never jumps between machines.

### Fixed

- Inside a status, rows from different machines are in the order herdr's panel shows: the
  agent that changed last on top. The hook also notes when its machine saw each change (pane
  token `switchboard_changed`), and the popup orders by that time. Before, what changed while
  the popup was closed came in interleaved machine by machine, because herdr gives no time for
  a change and two machines' counters cannot be compared. A change with no time (a machine
  without the plugin, or a change from before its watcher started) is placed at the last moment
  a popup was reading, still interleaved machine by machine, so it no longer jumps above every
  timed change; when no popup has read anything yet, at the opening time as before.
- `done` follows what a window drew, as in herdr's own panel, instead of a guess from each
  machine's focus. On each machine the plugin notes which agents a window drew, in a pane token
  (`switchboard_drawn`): `bin/drawn` runs at herdr's start and on the events that change what a
  window shows, and keeps a watcher that reads the local state once a second, because herdr
  sends no event when a window starts showing another machine. Only the windows the popup was
  opened from count, so a Mac's own screen that nobody looks at marks nothing seen. On a
  machine without the plugin, or with nothing drawn since its herdr server started, the guess
  from the focus still applies, and it now also counts work as seen once that machine's focus
  moves off the tab it finished in (other than by Enter in the popup). Differences that remain:
  what a window draws while Ghostty is behind another app counts as seen, a look at a machine
  shorter than about a second may not be noted, and when two windows show one machine at once,
  herdr sizes its layout after the one that attached or resized last. Disabling or removing the
  plugin takes the token off every pane. The install and update previews list the new startup
  and event commands.
- With the jump on, Enter on another machine's row no longer holds the popup while the
  connection to the Mac is set up: it waits for it 2 seconds at most, then focuses the pane
  instead, and the popup's close never waits for an ssh lookup (before, up to about 12 seconds
  with a Mac that did not answer).
- The jump types only into a herdr window whose terminal is Ghostty's, so AppleScript is never
  pointed at a Ghostty that is not running or not installed. A `herdr` CLI call in a Ghostty tab
  (`herdr --machine x agent list`) is not taken for a window, `herdr session attach <name>` is,
  and with several windows the jump types into the one you typed into last.
- The jump no longer types keys that the window's herdr does not bind. The helper on the Mac
  finds the herdr config of the window it would type into from that window's own environment,
  reads its `[keys]` and `[[keys.command]]` bindings and runs `herdr config check` on it. It
  does not jump when `[jump] prefix` and `goto` differ from that config's, when another binding
  is on goto's key or the prefix, when herdr reports a parse or read error or anything about
  those keys, when the window uses the server's keys (`--remote-keybindings server` or
  `HERDR_REMOTE_KEYBINDINGS=server`), when a key letter is upper case (shift in herdr), or when
  it cannot be sure (no `HOME` in the window's environment, or, without `tomllib`, a value that
  spans lines): Enter focuses the pane and the footer says to set them under `[jump]`.
- A helper on the Mac that never says it is ready (an older version does not) no longer makes
  every Enter wait: after 8 seconds the popup stops waiting for it, and Enter focuses the pane
  at once.

## [0.1.0] - 2026-11-15

First public release.

### Added

- A popup that lists every agent and terminal of every machine saved in herdr, sorted by what
  needs attention (blocked, done, working, idle, unknown, then terminals), with machines
  interleaved by their most recent change.
- Its own tracking of finished work, so an agent stays "done" until you have seen it, whichever
  machine you were looking at when it finished.
- A live preview of each pane, and a list that updates while it is open.
- Enter focuses the chosen pane, on this machine or on another one.
- `ctrl-y` copies the agent's last reply and `ctrl-o` opens the pane in a viewer where a mouse
  selection is copied, both through OSC 52.
- `ctrl-t` shows only the terminals.
- Configuration in `config.toml`: language, local machine label, refresh intervals and
  timeouts (`local_timeout` for this machine's herdr, `remote_timeout` for the others), colours,
  how to run herdr on other machines, and the cross-machine jump. A file or value it cannot use
  falls back to the default and is named in the popup's header.
- English and Spanish interface.
- A start-up check for Python 3.9 or newer and fzf 0.71 or newer that says what is missing and
  how to install it (without any `python3` on the herdr server's `PATH`, the pane says so and
  waits for Enter), and a message naming `[refresh] local_timeout` when this machine's herdr
  does not answer in time.
- `--demo`, which shows the interface over bundled sample data with no herdr, ssh or network.
- An optional jump that switches the herdr window on a macOS client running Ghostty to the
  chosen machine, typing the herdr keys set in `[jump] prefix` and `goto` (herdr's defaults,
  `ctrl+b` and `prefix+g`, unless changed). Off by default, and off for the run when a key is
  outside the accepted set; a pane it renames for the jump gets its name back even when the
  typing fails or a signal arrives. See [SECURITY.md](SECURITY.md) before enabling it.
- The popup removes its temporary files on every close, also when its window or session goes
  away (SIGHUP or SIGTERM), and in that case ends its own fzf.
- The programs it starts (herdr, ssh, osascript, the focus worker) get an environment without
  fzf's `FZF_*` variables or the path of the popup's run directory.
- README images made from `--demo`, and `docs/render.sh`, which regenerates them.
- Apache License 2.0, security policy, contributing guide and CI on Linux and macOS.

[Unreleased]: https://github.com/trustxai/herdr-switchboard/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/trustxai/herdr-switchboard/releases/tag/v0.3.0
[0.2.1]: https://github.com/trustxai/herdr-switchboard/releases/tag/v0.2.1
[0.2.0]: https://github.com/trustxai/herdr-switchboard/releases/tag/v0.2.0
[0.1.0]: https://github.com/trustxai/herdr-switchboard/releases/tag/v0.1.0
