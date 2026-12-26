# dsh-term-dict

[中文](README.md) | **English**

A cross-session glossary for DSH. Every new session starts blank: the model no longer knows what *your* "report"
or "the table" means. Write it down once; from then on the first mention in any session carries the agreed
meaning — no memory, no re-explaining.

It also picks up names you never wrote down: when the model meets a term the glossary does not have, it records
one; a name that keeps coming back across sessions is promoted into the general layer on its own. The detection
switch lives in *Settings → Advanced* (on by default).

Underneath are two plain-text files (general and task layers), a settings panel you can read and edit, and three
entries: look up, write, lint.

## Layout

| Layer | File | Holds |
| --- | --- | --- |
| General | `$DSH_HOME/evolve/dict/general.md` | terms valid across every kind of work |
| Task | `$DSH_HOME/evolve/dict/domains/<task-slug>.md` | terms valid only inside one kind of work, including per-workspace default targets |

One file per kind of work. The file header carries `> 任务类型：<display name>`; the panel lists that name.
A task layer may bind workspaces with `> 工作空间：<path fragment>` lines — the term only matches when the
session working directory contains one of the fragments; without workspace binding it applies to every workspace.

## Entry format

```md
## term name (alias: another name)

- 定义: one sentence, what it is
- 默认指代: what it points at by default when used alone
- 边界: what it is not
- 状态: 已确认 / 部分确认 / 待观察 / 已废
- 备注: optional; put "which one wins when names collide" here
```

Only the definition is required. Aliases go into the heading parentheses; looking up an alias is equivalent
to looking up the term name. The type (term / target / archived) is inferred from which fields are present
and is not written to the file.

## Tools

| Tool | Purpose |
| --- | --- |
| `dict` | Single entry: `action=lookup` (index when `term` is omitted) / `write` / `lint` / `mute` / `unmute` |
| `dict-lookup` | Look up only: index or full entry text; aliases match too |
| `dict-write` | Write only: add or update one entry, keeping a `.bak` first |
| `dict-lint` | Lint only: empty definitions, missing status, duplicate names, alias clashes, cross-layer copies, near-identical names |

A miss is a normal result, not an error: the tool answers with near-miss candidates instead of failing.

## Auto-activation

The first time a term or alias appears in a session, its meaning is injected into the model context through
the official runtime-context channel. Once per session per term; the state lives in
`$DSH_HOME/evolve/dict/.activation.json`, so restarting or resuming does not inject twice.

- **Timing**: words in the user message apply before that model call; words in the model's own reasoning or
  output apply from the next step or next turn (the stream already being generated cannot be changed).
- **Scope**: all presets are enabled by default (`presets` defaults to `*` = every preset, including new ones; general sessions always get it).
  The *Settings → Advanced → presets* list shows every local preset with all checked by default; unchecking a preset removes it from
  injection and the dictionary tools; unchecking all means only general sessions. When the local roster cannot be fetched, type ids
  manually (`*` means all).
- **Limits**: 64 terms per session, 12000 characters in total, entries not truncated — all adjustable.
- **Skipping**: pick local workspaces in the panel (path-substring match, so a parent directory also covers its subdirectories) or type extra fragments (`skipWorkspaces`); session ids go through `skipSessions`; the
  composer button controls the current session, and each task layer can be forced on or off per session.

## Term detection

At session start the plugin injects the judgment rules and the path of a per-session ledger. The standard
template lives at `$DSH_HOME/evolve/dict/auto/template.md`: every candidate block needs `EVID:` and `结论：`,
and the conclusion must exceed 10 non-whitespace characters; a write that misses either is rejected.

- **Refreshed per request**: a new user request invalidates the previous check; the current request must write again.
- **Turn gate**: when the turn is about to close, a missing valid block or a missing report line forces one extra step (only once).
- **Report line**: one line at the top of the reply, `> **词条检测**：…`, with the detection/recording result.
- **Candidate weight**: accepted candidates are counted across distinct sessions; at 3 sessions with a definition or default target, the term is promoted into the general layer with status `待观察`. Weights live in `auto/weights.json` and are never injected.
- **Consecutive edits**: the 3rd consecutive update of the same term through `dict-write` is rejected and the model must ask the user first; manual panel edits are not counted.
- **Off**: turning the detection switch off stops injection, ledger creation and counting. Installing `evolve` disables the same set.

## Settings panel

Settings → *Term dictionary*:

- **Left roster**: general and task layers grouped, with term counts on the right; create task layers, rename them and bind workspaces.
- **Right pane**: the title row has "+ New / Structure / Settings" on the right; the content box starts with search, Export / Import and a Terms / Raw-text toggle. The skills group comes first (expanded by default, click its header to collapse), followed by terms grouped by status (a group's "+" creates a term with that status preselected); each row shows the term name, a one-line definition or default-target summary, "not injected" when applicable, and ›. Click a row to expand the inline editor (type and location dropdowns, fields, Delete / Cancel / Save at the bottom); the bottom shows the file path and save state.
- **Settings page**: auto-activation switch, the three injection limits, term detection switch, allowed presets and skipped workspaces.
- **Structure page**: modules are the global list and types are checkbox combinations; removing a module scans its impact first and only touches data after 24 hours, with an undo window.

## Term packs and skills

The top of the right content box has **Export** and **Import**, for moving a set of conventions to another machine or workspace, or handing it to someone you work with.

- **Export**: pick the layers (or individual terms) and the skills to take along; the result is one markdown file. A skill travels with its extra files (text files such as the scripts under `tools/`), which are restored verbatim on import.
- **Import**: preview first — it shows "Import into: <current layer> (current layer)" and the new / duplicate counts for the target layer files, and writes nothing until you confirm. **Everything is written into the current layer selected at import time** (the `<!-- layer: … -->` marker records only the source layer and does not change the target; skills follow the same layer, and a missing task layer is created for the given slug); only direct API calls without `layer` fall back to the pack's source-layer markers. Collisions are skipped by default and can be overwritten on import; a `.bak` is kept before writing. Switching layers hides an unconfirmed preview; a successful import reloads the current layer and roster, so new entries appear immediately.
- **Skills panel**: the skills under the dictionary skill root are listed in the leading skills group of the right pane (click its header to collapse or expand); rename one or edit its aliases in place (the name is written back to `name` in the frontmatter — that is the name the model calls), or delete it. Both keep a `.bak` first.

The pack format is markdown comment headers plus body: `<!-- layer: … -->` / `<!-- task: … -->` sections for terms, `<!-- skill: … -->`, `<!-- name: … -->`, `<!-- description: … -->`, `<!-- file: relative/path -->` for skills and their extra files. Hand-written packs are accepted too; a file that is just one `SKILL.md` imports as a single skill.

## Local routes

The host half registers 31 loopback-only routes under `/dsh-term-dict`; state-changing requests must also be
same-origin (cross-site writes from a browser get 403). Non-browser clients without those headers still work.

| Group | Routes |
| --- | --- |
| Layers and entries | `GET /api/list`, `GET /api/read`, `POST /api/write`, `POST /api/rename`, `POST /api/create-layer`, `POST /api/workspace`, `GET /api/workspaces` |
| Sessions | `GET /api/session-state`, `POST /api/session-mute`, `POST /api/session-mute-clear`, `GET|POST /api/session-layers` |
| Structure | `GET /api/schema-scan`, `POST /api/schema/module-remove`, `POST /api/schema/module-cancel`, `POST /api/schema/module-add`, `POST /api/schema/module-def`, `POST /api/schema/type-enable`, `POST /api/schema/type-module`, `POST /api/schema/type-add`, `GET /api/schema/type-scan`, `POST /api/schema/type-remove`, `POST /api/schema/type-unremove` |
| Packs and skills | `GET /api/export`, `POST /api/import`, `GET /api/skills`, `GET|POST /api/skill`, `POST /api/skill/meta`, `POST /api/skill/delete` |
| Settings | `GET|POST /api/settings`, `GET /api/presets` (the local preset roster used by the allowlist) |

## Data

Everything lives in `$DSH_HOME/evolve/dict/`: `general.md`, `domains/<slug>.md`, `.settings.json`,
`.activation.json`. Detection data lives in `auto/`: `template.md`, `work/<session-id>.md`, `weights.json`,
`archive/`. The dictionary files are plain text and can be edited by hand; the plugin keeps a `.bak`
before writing. Uninstalling does not delete them.
On first run, if the general layer does not exist, the plugin seeds two term entries ("词条", alias 词目,
and "词典", aliases 字典/术语字典; both type 称谓型 with all modules filled in). An
existing dictionary is never overwritten.

## Install

```sh
dsh plugin --profile desktop add github:taoziliyouchong/dsh-term-dict
```

Restart DSH afterwards; replace `desktop` with your profile name if you use another one.
Requires DSH >= 0.2.1-alpha.1 (lower bound inferred from the services and slots the plugin uses, all present in alpha.1); verified on 0.2.1-alpha.3 and 0.2.2-rc.1, later versions untested.

## Development

```sh
npm install
npm run build:client    # regenerate lib/client.js from src/entry.jsx
npm run check:client    # committed bundle matches the source
npm run check           # syntax
npm run smoke           # nine checks: structure, composition, host tools/routes, activation defaults, seed entries, detection template, candidate weights, bundle, leftovers
```

`lib/client.js` is a committed build artifact: installing from GitHub does not run a build, and without the
bundle the panel never appears. `react`, `react/jsx-runtime` and `react-dom` stay external (the DSH client
module table provides them), and the envelope `window.__ModuleLoader__.load({ id, factory })` must carry the
package name as `id`.

## Limitations

- Auto-activation matches exact term names and aliases only; near-misses are suggestions, not automatic.
- Task-layer terms match every workspace when unbound; when bound, they match only when the session workspace
  contains one of the fragments, unless a session override allows them.
- The panel routes are loopback-only: on a remotely accessed DSH the panel returns 403.
- Entries are plain text split by level-2 headings; hand edits must keep the `## name` heading.
- Detection candidates are written by the model; the plugin checks the template shape, length, report line and write path, not the judgment quality. The write gate covers the `write`/`edit` tools only; shell writes bypass it.
- Promotion always targets the general layer with status `待观察`; it is not routed per task layer and still needs human confirmation.

## Feedback

Open an issue: https://github.com/taoziliyouchong/dsh-term-dict/issues

Please include the DSH version, the plugin version, the exact error text and a screenshot.

## License

MIT
