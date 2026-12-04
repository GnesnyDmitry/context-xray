# Context X-ray

**See what Claude Code reads in your Obsidian vault — and what its memory is missing.**

![A Claude Code session's context growing, file by file](docs/replay.gif)

## Install

**Easiest — ask Claude Code.** Paste this into Claude Code:

```
Install the Obsidian plugin https://github.com/GnesnyDmitry/context-xray into my vault
```

Then restart Obsidian, click **Connect** in the window that appears, and restart Claude Code.

**Or with [BRAT](https://github.com/TfTHacker/obsidian42-brat):** «Add beta plugin» → `GnesnyDmitry/context-xray`, enable **Context X-ray**, click **Connect**.

Needs Obsidian desktop and Python 3 (Windows: install it from python.org). Recording starts with new Claude Code sessions; `/xray` has something to say after a few finished sessions.

<details><summary>Steps for Claude Code</summary>

1. Find the vault: the folder with `.obsidian/` the user means; if several, ask which.
2. Download the latest release into `<vault>/.obsidian/plugins/context-xray/`:
   `https://github.com/GnesnyDmitry/context-xray/releases/latest/download/main.js` and
   `https://github.com/GnesnyDmitry/context-xray/releases/latest/download/manifest.json`
   (`curl -fL -o <file> <url>`; on Windows `Invoke-WebRequest <url> -OutFile <file>`).
3. Add `"context-xray"` to the JSON list in `<vault>/.obsidian/community-plugins.json` (create `["context-xray"]` if the file is missing). Keep the other entries.
4. Tell the user: restart Obsidian (allow community plugins if it asks), click **Connect** in the Context X-ray window, then restart Claude Code. Do not edit `~/.claude/settings.json` yourself — the plugin does it after the user agrees.

</details>

## Use

- **Watch** — open «Claude context» from the left ribbon. Every live Claude session gets its own color; press ▶ to replay how its context grew.
- **Ask** — type `/xray` in Claude Code. You get a short list of problems with one fix each, and you choose what to apply.

| Type | Looks at |
| --- | --- |
| `/xray` | all sessions of the last 14 days |
| `/xray 30 days` | a longer period (up to 30 days) |
| `xray this session` | only the session you are in |
| `/xray last` | the last finished session |

---

## What `/xray` finds

- **Stale briefings** — notes sessions start from that are older than the decisions beside them, so work follows outdated rules. Shown first.
- **Misses** — what Claude looked for and didn't find: missing or misplaced notes.
- **Stale reads** — old or archived notes it still opens.
- **Heavy notes** — big files almost every session reads (tokens every time).
- **Re-reads and searching** — notes that are hard to find or too long. A re-read counts as waste only when the file is unchanged and still in context: reads after compaction and reads of a file that changed (a re-rendered image, an edited note) are counted apart, not as waste.
- **Rework loops** — a vague request followed by corrections ("no, darker", "again") in any language, and what to write down so the first answer lands.
- **Dead notes** — notes no session opened in the period.

Claude double-checks every finding before showing it. Nothing changes until you choose.

## The graph

| Folders | Claude sessions |
| --- | --- |
| ![Notes colored by folder](docs/projects.png) | ![Two sessions with their routes](docs/graph.png) |

- **Folders** — notes colored by project folder.
- **Claude sessions** — notes in Obsidian purple, every file a session touched in its color, its route in the order it went, and a ripple on each new read. A note opened by two sessions is split into both colors.
- Tick sessions on and off, hover a note to see its links, double-click to focus.
- Notes that point to each other with `path/to/note.md` in backticks get real links on the graph. Your notes are never modified.

## Privacy and storage

- Recording runs in a Claude Code hook: zero model tokens.
- Only paths are recorded, never file contents, kept inside your vault in `.obsidian/context-xray/`.
- Finished sessions are kept 30 days, then deleted automatically. Reports live in the chat only.
- Nothing outside the vault changes until you click **Connect**; the window lists exactly what will be added.
- Updates keep your data. «Disconnect from Claude Code» in the plugin settings removes the hooks, the skill and the data.


## License

MIT
