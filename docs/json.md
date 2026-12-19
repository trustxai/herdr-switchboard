# The rows as JSON, for other programs

Switchboard can hand its rows to another program, such as a small floating window or a status
bar, and take a click back as if it were Enter in the popup. Three commands do it, and a fourth
shows a row's last lines:

| Command | What it does |
| --- | --- |
| `switchboard --rows --json` | prints the rows once, as one JSON document |
| `switchboard --watch --json` | prints a document per line, each time the rows change, until stopped |
| `switchboard --goto <row id>` | goes to that row, as Enter does, and prints the result as one JSON line |
| `switchboard --preview <row id>` | prints the last lines of that row's pane, with their colors, as text to show |

The program reads, sorts and labels nothing itself: Switchboard reads every machine, decides what
is `done`, sorts the rows, and moves the herdr window. The reader draws the rows in the order they
come and passes a row's `id` back to `--goto`.

## Running them

Run them on the machine whose rows you want, which is usually the Mac in front of you, with the
plugin's own copy of the program:

```sh
root=$(herdr plugin list --json | python3 -c 'import json, sys
print(next(p["plugin_root"] for p in json.load(sys.stdin)["result"]["plugins"]
           if p["plugin_id"] == "trustxai.switchboard"))')
python3 "$root/bin/switchboard" --watch --json
```

They need Python 3.9 or newer and herdr, like the popup, but not fzf.

**The popup's config and state.** Inside herdr, the plugin's directories come in
`HERDR_PLUGIN_CONFIG_DIR` and `HERDR_PLUGIN_STATE_DIR`. A program started outside herdr does not
have them. When neither is set and herdr has a directory for this plugin, these three commands
take both from herdr's layout: `$XDG_CONFIG_HOME/herdr/plugins/config/trustxai.switchboard` and
`$XDG_STATE_HOME/herdr/plugins/trustxai.switchboard` (`~/.config` and `~/.local/state` when the
XDG variables are not set). So they use the popup's `config.toml` (refresh intervals, labels, the
jump's keys) and the popup's record of what you have seen. `--preview` takes the popup's
`config.toml` the same way. They keep that to themselves: the
programs they start do not get those variables. Set the variables to use other directories.

**They do not change the popup's state.** Only the popup writes `recency.json`, its record of
what you have seen. `--rows --json` and `--watch --json` never write it, the snapshot cache, the
popup's acks or the picks file below. They read them, so `done` and the order match what the popup
would show; `--watch --json` also picks up what a popup saves later. `--goto` writes one thing: a
line in the picks file (see below).

**Trying them without herdr.** `--demo` works with all three and uses the bundled fixtures:
`python3 bin/switchboard --demo --watch --json`, or `--demo --goto <id>`, which prints what it
would have run.

## `--rows --json`

Reads this machine and every enabled saved machine in parallel, with the same timeouts as the
popup, prints one document and exits 0. A saved machine that does not answer in time is `down`.

It reads the list of saved machines and this machine's state at the same time. If this machine's
herdr does not answer, it prints the document with `error` set and no rows, and exits 1. The
saved machines are not read then: those it could still list show as `pending`, and usually there
are none, since the list comes from the same herdr.

## `--watch --json`

Prints one document per line (JSON Lines: UTF-8, one `\n` after each document, flushed at once)
and keeps running.

- **The first line** comes as soon as this machine has been read. Saved machines still being read
  are `pending`, or `stale` with the rows the popup kept from them (at most `cache_max_age` old).
- **After that, a line only when the document changes.** `ts` alone does not count as a change.
- **A heartbeat every 30 seconds**: the same document again, with a new `ts`. A reader that gets
  no line for much longer than that can treat the stream as dead and start a new one.
- **The refresh is the popup's.** This machine is read every `[refresh] local_seconds` (1 s),
  and also as soon as another machine answers. Each saved machine is read every
  `remote_seconds` (3 s), each in its own thread and over the same shared ssh connection as the
  popup. The list of saved machines (`herdr machine list`) is read again every 60 seconds.
- **When this machine's herdr stops answering**, the stream goes on. Each line keeps the last rows,
  `error` says what failed, and this machine's state turns `stale`. It keeps trying.
- **Rows older than `cache_max_age`** (30 minutes by default) go: a saved machine shown from the
  popup's saved copy, or whose reads keep failing, turns `down` with no rows once its rows are
  that old, until it answers again.
- **It exits with status 0** on SIGTERM, SIGINT or SIGHUP; when its standard output is closed
  (the reader went away); and, when its standard input is a pipe, when that pipe is closed. So a
  parent that holds the pipe and dies takes the stream with it. Standard input that is not a pipe
  (a terminal, `/dev/null`) is not watched. Reads still under way end with it.

**Nothing counts as in front of you.** The popup counts what is in this machine's focused tab as
seen, because you just opened it from there. The stream cannot know whether anyone is looking, so
there a piece of work stays `done` until something else shows it was seen (see
[What `done` means](#what-done-means)):

- the window drew it: the plugin's hook noted it, for a window the popup has been opened from;
- a popup counted it as seen (the stream reads that from `recency.json` when it changes);
- `--goto` picked its row (the stream reads the picks file when it changes);
- the reader says it was picked, as below;
- on a machine without the plugin, and only for a `done` of Switchboard's (never for one herdr's
  server reports): herdr turned it from `done` to idle, or that machine's focus left the tab it
  finished in.

**Saying a row was picked.** `--goto` already records the pick, and the stream reads it within a
second. A reader that wants it at once can also write one line to the stream's standard input:

```json
{"ack": "<row id>"}
```

What finished in that row's tab then counts as seen in this stream, as after Enter in the popup,
a `done` that herdr's server still reports included. It counts only the work the row's agents are
at now: a piece of work that finishes after the ack is `done` again. It is not written anywhere.
Other lines are ignored.

## What `done` means

A row is `done` when its agent finished a piece of work you have not seen yet. Switchboard decides
it; it does not pass herdr's status through. Work counts as seen once there is positive evidence
that you saw it after it finished:

- a window the popup has been opened from drew it: the plugin's hook on that machine noted it;
- the popup was opened on its tab (the popup only: `--rows --json` and `--watch --json` take no tab
  as in front of you);
- its tab was picked: Enter in the popup, `--goto` (its line in the picks file, which
  `--rows --json` and `--watch --json` read too), or a line `{"ack": "<row id>"}` on the standard
  input of `--watch --json`.

Each piece of evidence is for the work the row showed then: when the same agent finishes again,
that new piece of work is `done` until there is evidence for it.

**When herdr's server says `done`.** herdr keeps a piece of work done on the server until
something focuses it through herdr's API, and a herdr window that attaches again counts everything
already finished as seen in its own panel while the server still says done. So such a row shows
`idle` once Switchboard has the evidence above, and stays `done` until then. Nothing weaker counts
for it: not the first time Switchboard reads a machine, and not where that machine's focus is or
has been.

**When herdr's server says idle.** herdr counts as seen whatever finishes in a machine's active
tab, even while you look at another machine, so its idle does not say you saw the work. Such a row
is `done` here when its agent finished a piece of work and none of the evidence above came, except:

- it is the first time Switchboard reads that machine: everything finished by then counts as seen;
- on a machine where the plugin's hook has noted nothing (it is not installed there, or nothing was
  drawn since its herdr server started), Switchboard guesses from that machine's focus: herdr
  turned the row from `done` to idle, that machine's focus left the tab it finished in, or it
  finished outside that machine's active tab.

## The document

```json
{
  "schema": "switchboard-rows/1",
  "ts": 1797567615.2,
  "version": "0.3.0",
  "error": null,
  "machines": [
    {"id": "", "label": "laptop", "state": "ok", "age": null},
    {"id": "workstation", "label": "workstation", "state": "ok", "age": null},
    {"id": "server", "label": "server", "state": "stale", "age": "40 s"}
  ],
  "rows": [
    {
      "id": "workstation|a|w1:p3|w1:t2",
      "kind": "agent",
      "status": "blocked",
      "machine_id": "workstation",
      "machine": "workstation",
      "workspace": "api",
      "tab": "rate-limit",
      "tab_named": true,
      "pane": "rate-limiter-review",
      "agent": "claude",
      "title": "rate-limiter-review",
      "cwd": "~/src/api"
    }
  ]
}
```

| Key | What it holds |
| --- | --- |
| `schema` | `"switchboard-rows/1"` |
| `ts` | when the line was written, in Unix seconds |
| `version` | the plugin's version |
| `error` | `null`, or why this machine's herdr did not answer |
| `machines` | this machine first, then the saved machines in `herdr machine list` order |
| `rows` | every agent and terminal, already sorted |

Each machine has:

| Key | What it holds |
| --- | --- |
| `id` | `""` for this machine; else the saved machine's id |
| `label` | its name, as the popup shows it |
| `state` | `ok`; `pending`, not answered yet; `stale`, the rows shown are older (from the popup's saved copy, or its last read failed); `down`, no rows to show: it never answered, or its rows passed `cache_max_age` |
| `age` | how old the rows are when `state` is `stale`, as the popup writes it (`40 s`, `3 min`); else `null` |

The rows come in the popup's order: blocked, done, working, idle, unknown, then terminals.
Inside a status, the change seen last goes first, whatever the machine. Draw them in that order and
do not sort them again. Use `kind` to filter. A machine that is `down` has no rows; show it as its
own row if you want it seen.

Each row has:

| Key | What it holds |
| --- | --- |
| `id` | the row's id, the one `switchboard --rows` prints before the tab; pass it to `--goto`, and do not parse it |
| `kind` | `agent` or `terminal` |
| `status` | for an agent `blocked`, `done`, `working`, `idle` or `unknown`, where `done` is Switchboard's (finished and not seen yet, see [What `done` means](#what-done-means)); `shell` for a terminal |
| `machine_id` | the machine's `id` (`""` for this machine) |
| `machine` | the machine's label |
| `workspace` | the workspace's name |
| `tab` | the tab's name, or its number when it has none |
| `tab_named` | `false` when `tab` is only the number |
| `pane` | the pane's name or its agent's title, with its position first in a split tab (`2 · npm run dev`); may be `""` |
| `agent` | the agent's kind (`claude`, `codex`, ...); `""` for a terminal |
| `title` | the title the agent or the shell set |
| `cwd` | the pane's directory, with the home directory as `~` |

Every string is plain text: no escape sequences, no control characters, no line breaks. A
character that is not valid Unicode is written as `?`.

**Versions.** A change that only adds keys keeps `switchboard-rows/1`: ignore keys you do not
know. Removing a key or changing what one means makes it `switchboard-rows/2`.

## `--goto <row id>`

Does what Enter on that row does in the popup, from outside it. Run it on the machine of the herdr
window, usually the Mac in front of you, with an `id` from the same machine's `--watch --json` or
`--rows --json`.

- **On macOS, with a herdr window in Ghostty whose keys are those in `[jump]`, and the jump on**,
  for a row of any machine, this one included: the popup's
  [cross-machine jump](../README.md#jump-to-another-machine), typed into that window from here.
  The window then shows that pane even when it was showing another machine. Before typing, it
  reads every machine once, to find a query only that pane matches in the navigator: it waits up
  to 3 seconds for the row's own machine and half a second more for the others, and a read still
  running then is stopped. If a machine has not answered by then, the pane takes a temporary name
  instead, as in the popup. A pane that is no longer on its machine is not typed for. `method` is
  `jump`.
- **Otherwise** (not macOS, no herdr window in Ghostty, other keys, `[jump] enabled = false`),
  when the row's machine did not answer in those 3 seconds, or when the jump would not type, the
  focus goes through herdr's API, as the popup's Enter does with the jump off:
  - a row of this machine: `herdr agent focus` (`tab focus` for a terminal) on this machine,
    `method` `local`;
  - a row of another machine: the same on that machine, `method` `focus`.

When the herdr window in Ghostty was found, it also brings that Ghostty window to the front. macOS
may ask once for permission to let the program control Ghostty.

Once it worked, it records the tab as picked, so neither the popup nor `--watch --json` shows that
work as `done` afterwards. It does not touch `recency.json`, which the popup may be writing at the
same moment: it appends one line to `picks` in the state directory, with the machine, the tab and
the change count of each agent in that tab as it read them. The popup takes that file in (it
renames it away, reads it and removes it) and keeps the picks in its record; `--watch --json`
applies new lines and leaves the file alone. A pick counts only the work it saw, never a later
one, and lines older than a day are ignored. A pick for work the popup has not read yet waits in its
record until it reads it, but never longer than a day and never after that pane closed, so it
cannot count the work of a later pane that gets the same id. That line is all it writes, and it comes after the
result line. For a machine that did not answer the jump's read in time, nothing is recorded.

It prints one line and exits 0 when it worked, 1 when it did not:

```json
{"ok": true, "method": "jump", "message": "the herdr window went to it on workstation"}
```

`message` is meant for people, in the configured language. An id that is not a row gives
`{"ok": false, "method": "local", ...}`.

## `--preview <row id>`

Prints the last lines of that row's pane, as the popup's preview shows them: text with its SGR
color codes, for a program to show, never to parse. It is the popup's own preview command, so a
program shows the same lines.

- `FZF_PREVIEW_LINES` in its environment says how many lines are wanted (40 when unset, or when
  it is not a positive whole number). It reads twice that many from the pane, drops Claude Code's
  input box and status line from the end, and prints the rest, so it can print more lines than
  asked: show the end of the text.
- It exits 0. When the pane cannot be read (it closed, or its machine does not answer), it prints
  one line that says so, in the configured language. An id that is not a row id prints nothing.
- A row of another machine is read on that machine, as in the popup: usually a second or two, but
  when that machine does not answer over SSH, up to about twice `remote_timeout` plus a few
  seconds (25 s with the default). Give it a time limit of your own, and stop it with SIGTERM,
  which also stops the SSH or herdr it is waiting on.
- Outside herdr it reads the popup's `config.toml`, like the commands above, and nothing of its
  state. In the popup's own preview, the popup's directories are already the ones in use.
- `--demo --preview <id>` previews a fixture row.
