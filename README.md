# MO2 Modlist Auto Sort

An MO2 plugin that sorts the left pane into a working override order, and
explains every placement it makes.

**Tools → DAG Sorter**, plus a right-click menu on selected mods.

## How it works

```
parse -> metadata -> nexus -> conflicts -> build -> sort -> export
```

Mods are placed into tiers by what they are, then ordered inside a tier by a
dependency graph built from evidence. Kahn's algorithm with a heap keeps the
result stable: the sort key is `(tier, subtier, original index, name)`, so a
mod only moves when something actually requires it to.

### Where a mod's tier comes from

In descending authority:

1. **A category you gave it** — asked for once, in a dialog, for mods nothing
   else could identify. Kept in `user_rules.json`.
2. **Its Nexus category**, resolved through your instance's `categories.dat`.
3. **MO2's own category.**
4. **The file tree** — a guess from what the mod ships. Decent, but it reads
   what a mod *contains* rather than what it *is*. For a mod that packs its
   assets into a `.bsa`, the archive's name table is read too, so a quest mod
   shipped as `Quest.esp` + `Quest.bsa` is not mistaken for a bare patch. Only
   archives the game will actually open are read (see below); their contents
   never feed the conflict graph, because a loose file beats an archived one
   whatever the left pane says.

Tools (BodySlide, Nemesis, Pandora, FNIS, PG Patcher, xEdit…) are detected
and excluded from being sorting requirements entirely — their *output* goes
at the bottom of the list, but the "mod" that generates it is not something
other mods load after. One tool alone was dragging an entire PBR block ~400
slots down the list before this existed.

### Where the edges come from

Ordered by authority, strongest first:

| edge | meaning |
|---|---|
| `user_rule` | you said so — always wins |
| `master_requirement` | a plugin's masters. A fact |
| `asset_path` | where files land. A fact |
| `shader_framework` | Community Shaders before anything using shaders |
| `skse_runtime` | two mods ship the same SKSE DLL and only one copy loads on your game version. A fact, read from the DLL's exports |
| `skse_version` | two mods ship the same SKSE DLL and both load: the newer build wins |

Neither SKSE edge is built on Skyrim VR. SKSE VR loads plugins through the same entry point as SKSE on 1.5.97, so a flat-screen build and a VR build of one plugin look identical from the file, and those pairs are ordered by the other rules instead.

| `loadable_plugin` | two mods ship the same plugin and only one copy has all its masters installed: that copy wins (Beeing Female NG's rebuilt FMR and Fertility Adventures plugins over the originals). A fact |
| `light_plugin` | two mods ship the same plugin and only one copy is ESL-flagged: that copy wins, so it keeps taking no full slot |
| `nexus_requirement` | the mod page's Requirements list |
| `name_extension` | `X - Patch for Y` is a placement statement |
| `file_conflict` | overlapping files, weakest and the first to yield |

Freezing a stack yields to soft edges and refuses on hard ones, so a freeze
can override a file conflict but cannot break a master dependency.

A `file_conflict` edge still needs a direction. On **Skyrim VR**, a mod whose name marks it as VR (the word `VR`, or `SkyrimVR`, `SKSEVR`, `VRIK`) wins over a flat-screen mod it shares files with, before anything below is considered; generated output still stays on top. Otherwise, in order: tier, then surface
rank (PBR over parallax over plain), then **family** — `Ruins Clutter Improved
PBR` wins over `Ruins Clutter Improved` — then **shape**: a handful of files
landing inside a big mod is a patch to it, and a mod whose files mostly land
inside one many times its size is aimed at that corner of it, so the narrower
mod wins. Generated output is never reordered by shape. Failing all of those,
the order you already had is kept.

### What it tells you about

- **Unresolved conflicts** — pairs it could not settle, asked once and
  remembered.
- **Mods with no category** — where the placement is a guess, and why.
- **Identical mods** — separate mods shipping byte-identical file lists.
- **Shadowed mods** — entirely overridden by something above them.
- **What changes hands.** Every plugin, `.bsa` archive, SKSE plugin and script whose winning copy comes from a different mod in the new order, listed before you confirm.
- **Full plugin slots, before and after.** The left pane decides which copy of a plugin the game reads, and an ESL-flagged copy takes no full slot. If the new order changes the count, the confirm dialog shows it, lists the plugins whose winning copy is no longer ESL-flagged, and warns when the result goes past the game's 254.
- **Things that will not load at all**, whatever the order: a plugin whose
  master is missing (and why — disabled mod, unticked, or not installed), an
  archive no active plugin opens, an SKSE DLL built for another game version,
  SKSE plugins whose Address Library file for this game version is missing,
  and `.esl` plugins on Skyrim VR without Skyrim VR ESL Support. Missing
  masters are judged on the copy of each plugin that wins in the new order.
  **Reported only.** Nothing is disabled, moved or deleted on the strength of
  it. The game's own Data folder and `overwrite/` count as installed, so
  `Update.esm` and Creation Club content are never called missing.

## Layout

```
mo2_dag_sorter/       the plugin - copy this folder into MO2/plugins/
  pipeline.py         the whole sequence, no MO2 and no Qt in it
  dag.py              edges, cycles, Kahn's algorithm, freezes
  tiers.py            what a mod is, and how sure we are
  scan.py             the file tree, and what makes something a tool
  tls.py              HTTPS for the direct path, same roots as the Extender
  archives.py         .bsa name tables, for tiering only
  skse.py             what an SKSE DLL says about itself
  loadcheck.py        what will not load - reported, never acted on
  slots.py            which copy of a plugin wins, and full-slot counts
  winners.py          which mod provides each plugin/archive/DLL/script, before and after
  launchcheck.py      will SKSE load what is installed - before launch, and on install
  install_action.py   what happens to a newly installed mod (rules; install_ui.py asks)
  modlist.py          reading and writing modlist.txt
  nexus.py            v1 metadata + cache    requirements.py  v2 GraphQL
  decisions.py        user_rules.json        backups.py       undo
  *_ui.py             the dialogs
  nexus_api.py        every Nexus call, through the API Extender
  vault_key.py        the shared key, when only the key is wanted
tests/                run without MO2 or Qt
tools/dag_sort_cli.py sort and report from the command line
```

### MO2 priority direction, since it is easy to get backwards

`modlist.txt` stores **highest priority first**. The bottom of the file is
priority 0, which is the **top** of the left pane, which **loads first** and
therefore **loses** conflicts. Internal lists here are in priority order:
index 0 is the top of the pane.

Line prefixes: `+` enabled, `-` disabled, `*` unmanaged (DLC/CC, pinned by
MO2 at the end of the file).

Separators and unmanaged entries keep their exact line positions and the
sorted mods are poured into the slots left over, so a run never disturbs your
own headings.

## Requires: MO2 Nexus API Extender

Every Nexus call this plugin makes goes through the
[Nexus API Extender](https://github.com/jturnley/MO2-Nexus-API-Extender).
That means one stored key and **one response cache** shared with your
other plugins, rather than a second copy of each kept here: a mod this
sorter looked up is already paid for when something else asks about it, and
a second scan does not re-ask Nexus for what has not changed.

### Cached, except when you ask

A full sort is served from cache wherever it can be: it is walking hundreds
of mods and almost none of them changed since yesterday.

**The right-click sort re-asks Nexus about the mods you selected**, and only
those. If you picked a mod because its requirements look wrong, a cached
answer is the one thing that cannot help you. Whatever comes back replaces
the cached copy, so the next full sort has it too.

**Requirements older than a week are re-asked on a full sort.** Requirements
are the part of a mod page an author edits after release — a patch is added,
a dependency is dropped — and nothing in the API says when that last
happened, so the only question available is the whole question. It is one
batched request per twenty mods, over v2, which needs no key and bills
against a different quota from everything else here. Tiers are not aged:
a mod's category is set once and essentially never changes.

The first sort after upgrading to 0.9.1 re-checks everything, because
entries written by earlier versions carry no timestamp and could be any age.

### When a batch comes back refused

Twenty mods go out under one query, which is what makes a 700-mod sweep
affordable. It also means Nexus can refuse all twenty over one id it will
not answer for — `Nexus rejected the query: Mod not found` — and the
nineteen good ones go down with it.

A refused query and a dropped connection are told apart, because they want
opposite handling:

| What happened | What the sorter does |
| --- | --- |
| Nexus refused the query | Split the batch and retry each half, until the id causing it is alone |
| The connection failed | Wait and carry on with the next batch; stop after three in a row |
| One id still refused on its own | Stamp it and report it, so no later sort pays to find out again |
| An id comes back `null` | Stamp it, but keep any answer already stored |

Splitting is bounded — about a dozen requests to isolate one bad id out of
twenty, not one request per mod. Batches it never got to are left stale, so
the next sort retries exactly those and nothing else.

Both halves of that mattered. Before 0.9.4 the first failure stopped the
whole sweep, so one bad id partway through a 740-mod list cost the 380 mods
behind it, on every run. And the reason never reached the report, which said
only that nothing had been looked up — so the report now names the failure
and counts what was missed.

An id that answers when asked alone is not a broken mod and is not treated
as one. It is stamped like any other answer.

The rest of the graph still comes from cache during that run. Placing one mod
correctly means knowing what everything else is, so the whole list is walked
either way — re-asking about all of it would spend hundreds of requests to
answer a question about three.

It is listed as a requirement rather than an optional extra. But a
requirement is a thing people skip, so nothing here fails without it - the
plugin falls back to its own connection, and the report says which one it
used. What you lose is the shared cache and the protected key.

With the Extender installed, **Tools → Nexus API Key** is the Extender's
dialog and this plugin does not add a second one of its own. Its own key
dialog only appears when the Extender is absent, so there is never a choice
between two identically named entries where one writes to an encrypted file
and the other to plain text in `ModOrganizer.ini`.

**A key is not required.** Mod requirements come from v2 GraphQL, which needs
no credential, so they resolve for everyone. A key is what lets the tiering
look up a game's category table on v1 when MO2's own connection is
unavailable.

## When a mod is installed

MO2 installs every new mod disabled, at the bottom of the left pane. When
an install finishes, the sorter asks what should happen to it:

- **Enable and sort** - switch it on and slot it into the existing order,
  asking only about the conflicts that involve it. The rest of the list
  keeps its order.
- **Enable only** - switch it on and leave it where MO2 put it.
- **Do nothing** - leave it off.

Tick **Do this automatically from now on** and it stops asking. To change
the answer later, use **Tools → New Mod Options**, which also offers "Ask me
each time" again. (The same value is the `on_install` setting under
Settings → Plugins: `ask`, `nothing`, `enable` or `enable_sort`.)

Reinstalling or updating a mod that is already enabled asks only whether
to place it again, and never remembers that answer for new installs.

## Speed

A full sort reads every mod folder, which on a list of 1,400 mods is most
of what a sort costs. Since 0.11:

- Folders are listed with `os.scandir` directly and several at a time,
  rather than through `os.walk`, which asked Windows about every directory
  a second time. Same files, same order.
- Placing a newly installed mod, the right-click sort and freezing reuse
  each mod's file list from the last sort, re-reading only folders that
  changed. A folder counts as changed when its own or its meta.ini's
  modification time moves (a reinstall, merge or replace), when MO2
  reports it installed or removed, and after any program MO2 runs
  (BodySlide, Nemesis and DynDOLOD write into mod folders).
- **Tools → Auto-Sort Left Pane always reads every folder afresh.** The one
  thing reuse can miss is a file added deep inside a mod folder by hand in
  Explorer while MO2 is open; a full sort, a program run or a restart picks
  it up.

Measured on a 1,398-mod list, warm disk cache, outside MO2: a full sort
went from 6.5 s to 2.4 s, and the sort behind placing one mod from 6.5 s to
0.9 s, with identical results. MO2's own refresh of the left pane after a
change comes on top of that and is not the sorter's to speed up.

## SKSE plugin check

Before SKSE or the game is launched from MO2, and right after a mod is installed, the sorter checks that SKSE will load what is installed, and warns if it will not:

- **SKSE itself** — the runtime DLL for your game version (`skse64_1_6_1170.dll`). Without it the loader will not start the game.
- **Each SKSE plugin against your game version** — read from its export table and version block.
- **Each SKSE plugin against your SKSE version** — the oldest SKSE it accepts, which SKSE enforces ("requires newer script extender").
- **Address Library** for the version you run, for the plugins built on it.
- **Plugin header version.** Plugins saved by the Creation Kit for 1.6.1130 and later carry header version 1.71; earlier game versions read them only with *Backported Extended ESL Support*. On those versions, ticked 1.71 plugins are reported unless BEES is installed and loads. The same check is in the sort's "will not load" report.

Only the copy of each plugin that wins in the mod order is judged, since it is the only one SKSE sees. The warning offers **Launch anyway** or **Cancel launch**, and can be told not to repeat itself about the same problems. Nothing is ever disabled or changed. MO2's own Script Extender Plugin Checker reads SKSE's log, so it reports after the game has run; this one reads the files, so it reports before. Results are cached by file size and date, so a launch costs a fraction of a second. Turn it off with the `check_skse_plugins` setting.

## If the right-click entries go missing

MO2 has no plugin API for the mod list's right-click menu — it is built in
C++ — so the sorter attaches itself to the widget instead.

Before 0.10.2 the entries vanished after almost anything you did in MO2.
The attachment is a Python object parented to MO2's widget, and nothing on
the Python side held on to it, so Python's garbage collector deleted it the
next time it ran. The widget still looked attached, so nothing put it back.
The sorter now keeps a reference to every attachment it makes, and
"attached" means a live attachment rather than a flag on the widget.

It can still be lost the ordinary way: MO2 rebuilds the mod list when the
set of installed plugins changes.

A watchdog notices and puts them back within a few seconds. If it has not,
**Tools → Restore Right-Click Menu** does it immediately and tells you what
it found:

| What it says | What it means |
| --- | --- |
| The entries were missing. Attached. | Fixed. |
| They were already attached, and have been reattached anyway. | They were there; the old attachment was replaced with a fresh one regardless. |
| The sorter has not finished starting up yet. | Run it once MO2's window is up. |
| MO2's mod list could not be found in this window. | A newer MO2 renamed or restructured it. Please open an issue. |

Nothing is only reachable from that menu. Every action it offers is also on
the Tools menu, so a lost hook costs convenience and nothing else.

## Install

Copy `mo2_dag_sorter/` into `MO2/plugins/` and restart MO2.

## Translations

Everything the plugin shows goes through Qt's translation system - menus,
dialogs, the sort report, and the explanations of why a mod has to load
where it does - so a language needs no code changes, only a `.ts` file.

The plugin reads MO2's own language setting and loads
`mo2_dag_sorter/translations/mo2_dag_sorter_<language>.qm` from its own
folder, so a translated release is still one folder to copy. A `.qm` of the
same name in MO2's `translations/` folder works too.

Included: Russian, by subirs on Nexus Mods (64Saratov on GitHub) - thank you!

To add a language:

```bash
pylupdate6 mo2_dag_sorter -ts mo2_dag_sorter/translations/mo2_dag_sorter_ru.ts
```

Translate the `.ts` in Qt Linguist and send it as a pull request; releases
build the `.qm` from it. Please say in the pull request that the
translation may be included in the plugin.

A few things stay in English on purpose. Category names are Nexus's own,
the sorter matches on them, and it stores the one you pick, so they are
shown as they are. Notes saved into `user_rules.json` stay English so the
file reads the same whatever language wrote it. The placeholders an ignored
SKSE warning is stored under ("the game folder", "not installed") are kept
English in the stored data, because a translated one would bring an ignored
warning back the day the language changed; they are translated on screen.

## Tests

```bash
python tests/test_dag_sorter.py
```

No MO2, no Qt, no network. The Qt dialogs are not covered — PyQt6 is not
importable outside MO2's embedded Python, so they are syntax-checked only and
need a live run to verify.

## Copyright and permissions

Copyright © 2026 jturnley (Illrigger on Nexus Mods). All rights reserved.

No license is granted. The source is published so it can be read and
audited.

- **You may** read it and run it.
- **You may not** redistribute this plugin, or any modified version of it,
  anywhere - including translated, repackaged or "fixed" builds - without
  written permission.

This plugin rewrites your mod list and uses your Nexus API key. Every copy users run has to be one
that has been reviewed, and that is only true of the official releases on
GitHub and Nexus Mods.

Translations and fixes are welcome as pull requests and ship in the
official releases with credit. Anyone is welcome to link to those releases.
