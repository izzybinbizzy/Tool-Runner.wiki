# Skyrim Utility Patcher - the guide

Skyrim Utility Patcher runs the generators of a Mod Organizer 2 setup for Skyrim SE / AE (shader caches, DynDOLOD's clean save, Synthesis, PGPatcher, the LOD tools, Pandora and more) in the right order, unattended, and puts your profile back exactly as it was. This page is the full guide; the [README](https://github.com/izzybinbizzy/Skyrim-Utility-Patcher#readme) is the short version.

**Contents:**
- [What a run does](#what-a-run-does)
- [Install and first run](#install-and-first-run)
- [The window](#the-window)
- [The steps](#the-steps)
- [The clean save and the save to play](#the-clean-save-and-the-save-to-play)
- [Each tool's own settings](#each-tools-own-settings)
- [Settings](#settings)
- [The setup file](#the-setup-file)
- [Command line](#command-line)
- [Where it keeps its files](#where-it-keeps-its-files)
- [Safety](#safety)
- [Troubleshooting](#troubleshooting)
- [Credits and license](#credits-and-license)

---

## What a run does

1. **Checks.** Every tool and setting is checked before anything changes: the tools are there, DynDOLOD is not unpacked over an older version and is in Expert mode, there is enough disk space, no game or download is running. A blocking problem stops the run with nothing changed.
2. **Preview.** It shows what will happen: the tools in order, every mod it switches off and why ("made by X", "replaced by X", "<plugin> needs <master> from <mod>"), the mods it replaces for good, when the game starts, and about how long it takes. Nothing changes until you press Start.
3. **Every output off.** The outputs of every step that will run are switched off before the first tool (plus every mod whose plugin needs one of them), so no tool ever reads its own or a later tool's old output.
4. **Each step in order.** For each step:
   - the old output is set aside in the run's backup;
   - the tool runs and is watched until it is done (or stuck);
   - its new output is filed into its own mod and switched on;
   - the load order is put back byte for byte.
5. **The end.** The load order is as before, plus this run's outputs (on), minus the mods they replace (off).

A run keeps a record (`journal.json` in its run folder). If the PC crashes or loses power mid-run, the next start offers **Put my profile back**, and everything is restored from that record - keeping what you ticked, unticked or installed in Mod Organizer during the run or since.

## Install and first run

**Requirements:**
- Windows 10 or 11
- Skyrim SE / AE (Steam or GOG); not Skyrim VR
- Mod Organizer 2.5
- [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0)
- SKSE, for the steps that start the game
- each tool you want it to run, in Mod Organizer's Executables list
- optional: [DevBench](https://www.nexusmods.com/skyrimspecialedition/mods/181326)

1. Unpack the zip anywhere outside the game folder and outside Mod Organizer, for example next to DynDOLOD and xLODGen.
2. Start `Skyrim Utility Patcher.exe` on its own. Do not add it to Mod Organizer's Executables list: it closes and starts Mod Organizer itself between steps.
3. **New setup** (Ctrl+N): pick `ModOrganizer.exe`, its instance and the profile. The steps are found from the Executables list and put in the default order; a tool you do not have is left out. **Find my tools** says which tools the list holds, which are on your PC but not listed, and where to get the rest, and adds the ones it found to the list (with Mod Organizer closed). Outputs are named `<output> - <profile>` (for example `DynDOLOD Output - My Profile`), so every profile keeps its own.
4. **Settings** (Ctrl+,): pick each step and press **Learn its settings (opens its own window)** (see [Each tool's own settings](#each-tools-own-settings)).
5. **Check** (F5). When it is clean, press **Start** (Ctrl+Enter).

## The window

- **Left:** the steps, each with its tick, the last time it ran and how it went.
  - Right-click a step to run it alone, run from it, or run up to it.
  - Space switches the selected step on or off.
  - Alt+Up / Alt+Down moves it.
- **Right:** the running step, its time left, the tool's own progress and plain messages.
- **Start and Stop:** always in the same place.
  - **Stop now** ends every program the run started at once and puts everything back (under a minute).
  - **Stop after this step** lets the step finish first.
- **History** (Ctrl+H): every past run with its steps, times, notes and log; **Open its folder**.
- **Run again from <step>:** shown when the last run failed or was stopped - starts it again at the step that did not finish; the steps before it are not run again.
- **Queue:** run several setups one after another. Tick them, put them in order, and choose whether a failed run ends the queue or the next setup starts anyway (a stopped run always ends it).
- **What MO2 changed** (Ctrl+M): every mod added to or removed from Mod Organizer, and in each profile every mod added, removed, ticked, unticked or moved (and into which section), with when and whether a run did it. **Look now** notes the current state.
- **Alerts** when a run ends: a Windows notification and a sound (on), a taskbar flash (off). The window never pulls itself or any tool to the front.
- **Closing the window during a run asks first:** stop the run and close (the window closes once your profile is back), or keep the window open. Nothing keeps running after the window is gone.
- **Each step's last run:** pick a step to see when it last ran, how it ended and whether its output still matches your load order. The log shows the run step by step in plain words; tick **Detailed** for every line.
- **For every player:** the keyboard alone works everywhere (Tab, the arrow keys, Space, Esc closes a panel, Ctrl+F finds a setting and names the other steps whose settings hold the word), and screen readers (Narrator, NVDA, JAWS) hear what changes - the running step, a step waiting for you, the result - and each step with its state. The title bar and the taskbar button show the running step and its progress. Settings > The window's look has a High contrast look (followed by itself while Windows has high contrast on), a color-blind safe look and a bigger text size; the window fits small screens.

## The steps

The default order (from dyndolod.info and the Landscape Fixer and PGPatcher pages):

| # | key | step | notes |
|---|---|---|---|
| 1 | `shaders` | Shader caches | The game builds each shader mod's cache at its main menu. Only rebuilt when the shader mod, its settings, a shader feature mod or the game changed (Settings). |
| 2 | `cleansave` | Clean save | DynDOLOD's clean save, in game. Off in a new setup. |
| 3 | `wryebash` | Wrye Bash | Guided: the window asks you to build the Bashed Patch and press Done, then files the patch into its own mod. Off in a new setup. |
| - | `easynpc`, `upf`, `smash`, `reqtificator` | EasyNPC, zEdit's patchers, Mator Smash, ReqTificator | Guided the same way, each only where Mod Organizer's list holds it, and off in a new setup. The first three go before Wrye Bash, ReqTificator after Synthesis. |
| 4 | `synthesis` | Synthesis | Your saved Synthesis pipeline. |
| 5 | `landscapefixer` | Landscape Fixer | Before PGPatcher, xLODGen, TexGen and DynDOLOD (its author's order). It replaced SnowFixer and AutoBlend, which are not supported. |
| 6 | `pgpatcher` | PGPatcher | Before TexGen, TreeLODGen and DynDOLOD. |
| 7 | `xlodgen` | xLODGen | Terrain LOD, before DynDOLOD. |
| 8 | `acmos` | ACMOS Road Generator | Paints roads into the terrain LOD xLODGen just made. |
| 9 | `grass` | Grass cache | Faster NGIO, or the game itself. A current grass cache comes before grass LOD. |
| 10 | `treelodgen` | TreeLODGen | Before TexGen. |
| 11 | `texgen` | TexGen | Before DynDOLOD / AnvilLOD. |
| 12 | `dyndolod` | DynDOLOD | After every other patch. |
| 12 | `anvillod` | AnvilLOD | In place of DynDOLOD. |
| 13 | `pandora` | Pandora Behaviour Engine+ | |
| 14 | `playsave` | Save to play | Off in a new setup. |

A step whose tool sits idle for the setup's idle time (2 minutes) is checked: if it is done, the step goes on; if its window asks a question the runner knows, it is answered; an unknown question stops the step and shows its text. A box or game menu it does not know is never pressed: the step names what was on screen.

**Order rules.** Moving a step so that one of these breaks opens a warning with the reason:
- clean save before xLODGen;
- Synthesis and Wrye Bash before DynDOLOD;
- Landscape Fixer before PGPatcher and DynDOLOD;
- PGPatcher before TexGen, TreeLODGen and DynDOLOD;
- xLODGen before ACMOS and DynDOLOD;
- the grass cache before TexGen and DynDOLOD;
- TreeLODGen before TexGen;
- TexGen before DynDOLOD and AnvilLOD;
- DynDOLOD before the save to play.

## The clean save and the save to play

dyndolod.info's Help/Clean-Save explains when a clean save is needed. It says there is no need for one when only updating existing DynDOLOD plugins and Occlusion.esp, which is why the clean save is off in a new setup.

**New game:** the tick beside **START**. Tick it when you will start a new character after the run: a new game has no save to keep clean, so the clean save and the save to play are left out of every run while it is ticked (their rows say so, and the preview lists them as left out). Untick it once you play on an existing save again. It is kept in the setup.

**Clean save, with DevBench:**
1. Your newest save is loaded (never one the runner made) and left for a full minute.
2. DynDOLOD is switched off by its own menu's call, then 30 seconds.
3. You are taken off a horse and out of a fight. A werewolf or vampire lord form, a dragon in flight, a conversation, a menu or a scene is waited out first; a form or a mount that does not end stops the step and says so.
4. Where you stand is noted, and you and your followers go to the QASmoke test cell.
5. It saves there and the game closes.
6. Every old output is switched off.
7. That save is loaded past its missing-file warnings, left a full minute, and saved again. This is the clean save the rebuild starts from.

Only DynDOLOD's *generated* output is switched off; DynDOLOD DLL NG, its Resources and every other DynDOLOD mod stay on.

**Save to play:**
1. The clean save is loaded with every new output on and left a full minute.
2. You and your followers are taken back to the spot you stood on.
3. DynDOLOD is switched on again.
4. It saves as `Skyrim Utility Patcher - ready to play`. Load that save to play.

**Without DevBench**, both are guided: the window says each in-game step ("note exactly where you are", "go back to the place you noted") and waits for **Done**.

**Shaders:** the game never loads a save while its shaders compile, and a compile at the save-to-play start is reported (the shader cache was out of date).

## Each tool's own settings

The runner never draws a tool's options in its own window. Instead:

- **Learn its settings (opens its own window):** the tool opens through Mod Organizer, you set it up the way you always do and close it. The runner keeps every settings file the tool changed (in its own folders and in Mod Organizer's overwrite). Before each run of that step those files are put in place, and after it they go back to what they were, also after a failure or a crash.
- **To change a setting**, learn it again.
- TexGen and DynDOLOD keep their window's values in no file; their values are read off their own debug log instead, and a run notes any value that differs from what was learned.
- **Find the mods it is built from** (LOD steps): the mods in your profile that change grass, trees or landscape, each with its Nexus page, plus the LOD tool's help pages. On a Community Shaders setup, dyndolod.info's Community Shaders page comes first. The runner never guesses another author's values.
- **Check its tools for updates:** each tool's newest version from Nexus or GitHub. **Open its download page** opens it in your browser; the runner downloads and installs nothing.

## Settings

| setting | what it does | default |
|---|---|---|
| Shader caches | rebuild when changed / every run / never | when changed |
| Idle time | minutes a tool may sit with no work before it is checked | 2 |
| Free disk space | GB a run needs before it starts | 20 |
| Alerts | notification, sound, taskbar flash | on, on, off |
| Before / after a run | commands run before the run starts (must succeed) and after it ends | none |
| Preview before a run | the what-will-happen box | on |
| Backups kept | runs whose old outputs stay in the backups folder (0 = all); below it, how much room they take and **Keep only the newest now** | 5 |
| Lower priority | the tools run at a lower priority, so the PC stays smoother | off |
| After the run | the PC stays on, sleeps or shuts down (a minute's notice with Cancel; only after a run that finished unless set) | stays on |
| Reminders | while a step waits for you in the game, a reminder every so many minutes | off |
| Character | the character whose saves the in-game steps load (the characters with saves are listed under it); a save of another character is never loaded - a named one is refused with both names, an earlier clean save of another character is passed over | your newest save |
| What MO2 changed | profiles and mod-name beginnings to leave out of that view | none |
| Share this setup | writes a copy another player can import: steps and options, with every path of your PC, its Mod Organizer and backup folder and its before / after commands taken out (names masked, in the file name too); a PGPatcher settings set it names is listed for the other player to make | - |
| New versions of this program | at most once a day, when the window opens, its download page is asked for the newest version; a newer one shows a bar with its download page and **Not now** | on |
| The window's look | a theme, applied at once (a copy of `Theme template.json` in the Themes folder; every value says where it shows) - the title bar, border and error box take its colors too (Windows 11) | built-in |

## The setup file

Each setup is a JSON file in `Skyrim Utility Patcher Data\Setups\`. The window writes it; you rarely need to open it. Unknown keys are kept as they are.

**Top level:**

| key | meaning |
|---|---|
| `name` | the setup's name |
| `mo2.exe`, `mo2.instance`, `mo2.profile` | Mod Organizer, its instance folder, the profile to run |
| `backups`, `scratch` | where old outputs are kept and where tools write before their output is filed |
| `outputPattern` | how outputs are named (`{output} - {profile}`) |
| `shaderRebuild` | `whenChanged`, `always` or `never` |
| `idleMinutes`, `minFreeGb`, `keepBackups` | the settings above |
| `alerts` | `notification`, `sound`, `flash` |
| `beforeRun`, `afterRun` | commands, one per line |
| `lodOutputs` | the LOD outputs switched off while the LOD tools run |
| `placement` | where generated plugins go in the plugin list (for example `PGPatcher.esp` last among masters, `DynDOLOD.esp` and `Occlusion.esp` at the end) |
| `gameFolderWrites` | false: nothing is written into the game folder (the game-run grass cache needs NGIO's PrecacheGrass.txt there, so that route asks for true) |
| `steps` | the steps in order: `step` (its key), `on`, `settings` |

**Step settings most steps share:**

| key | meaning |
|---|---|
| `executable` | the tool's title in Mod Organizer's Executables list |
| `args` | extra arguments for the tool |
| `output_mod` | the mod its output is filed into |
| `output_dir` | where the tool writes before the output is filed |
| `deadline_min` | the longest the step may take |
| `disable_during` / `enable_during` | mods switched off / on while this step runs |
| `replaces` | mods its output replaces for good (switched off at the end) |
| `worldspaces` | (xLODGen, DynDOLOD) the worldspaces, or `all` |

**Step-specific settings:**

| step | keys |
|---|---|
| `shaders` | `caches` (each: `shader_mod`, `output_mod`, optional `settings_mod`), `launch_executable` |
| `cleansave` | `interior_cell` (QASmoke), `wait_s` (60), `dyndolod_wait_s` (30), `dyndolod_off`, `save` (a save to load instead of your newest), `launch_executable` |
| `wryebash` | `patch` (the patch file's name) |
| `acmos` | `reads` (the LOD folder it paints), `then_move_to_mod` |
| `grass` | `by` (`fasterngio` or `game`), `fasterngio_exe` |
| `treelodgen` | `exe`, `dyndolod` (DynDOLOD's folder) |
| `playsave` | `launch_executable`, `save` |

## Command line

The window is not needed for any of these:

```
"Skyrim Utility Patcher.exe" run --setup <file> [--only <step> | --from <step> | --until <step>]
"Skyrim Utility Patcher.exe" retry --setup <file>              the last run again, from the step that did not finish
"Skyrim Utility Patcher.exe" queue --setup <file> --setup <file> ... [--keep-going]   several setups, one after another
"Skyrim Utility Patcher.exe" check --setup <file>              the checks Start runs, nothing changed
"Skyrim Utility Patcher.exe" preview --setup <file>            what a run would do, nothing changed
"Skyrim Utility Patcher.exe" lod --setup <file> --step <step>  the mods a LOD step is built from
"Skyrim Utility Patcher.exe" updates --setup <file>            the tools' newest versions
"Skyrim Utility Patcher.exe" restore [--setup <file>]          put back a run that did not finish
"Skyrim Utility Patcher.exe" undo --setup <file>               undo the setup's last run
"Skyrim Utility Patcher.exe" tools --mo2 <ModOrganizer.exe> [--instance <folder>] [--add]   which tools it finds; --add puts the found ones in the list
"Skyrim Utility Patcher.exe" test-tools --setup <file>          each tool opened to the window a run presses; nothing pressed
"Skyrim Utility Patcher.exe" addon-check <file>                 what is wrong with an add-on file, in plain words
"Skyrim Utility Patcher.exe" stop                              stop the running run now (safely)
"Skyrim Utility Patcher.exe" stop-after                        stop it after the running step
"Skyrim Utility Patcher.exe" changes --setup <file> [--look]   what MO2 changed (--look: look now first)
"Skyrim Utility Patcher.exe" import --file <setup file> [--name <name>]   a setup file copied into the Setups folder
"Skyrim Utility Patcher.exe" bugreport [--setup <file>]        one zip for a bug report (that setup's last run), names masked
"Skyrim Utility Patcher.exe" share --setup <file> [--out <folder>]   a copy of the setup to share (paths and commands taken out)
```

Steps are named by their keys (see [The steps](#the-steps)). Exit codes:

| code | meaning |
|---|---|
| 0 | finished / clean |
| 1 | failed / refused |
| 2 | stopped |
| 3 | wrong arguments |
| 4 | (`updates`) a tool has a newer version |

## Where it keeps its files

`Skyrim Utility Patcher Data` beside the exe, or `%LOCALAPPDATA%\Skyrim Utility Patcher` when that folder cannot be written:

- `Setups\` - your setups
- `Runs\<run>\` - each run's record (`journal.json`), its `log.txt` and the load-order files from before it; `Runs\current log.txt` mirrors the running run's log
- `Backups\` - each run's old outputs (the last 5 runs)
- `Scratch\` - tools' working output before it is filed
- `Themes\` - `Theme template.json` and your themes
- `MO2 Changes\` - the What MO2 changed history (the last 10,000 changes)
- `Bug reports\` - the zips **Make a bug report** writes
- `Shared setups\` - the copies **Share this setup** writes
- `new version.json` - when it last asked for the newest version, and a version you set aside

Each setup keeps its newest 100 run records. FasterNGIO's grass route needs a folder path with no space, so it works in `ProgramData\SkyrimUtilityPatcher`.

To remove the program: Settings > **Remove its data** sends all of this (and its run backups and its ProgramData folder) to the Recycle Bin after a list of exactly what goes - your setups kept if you want; then delete the program. The output mods stay in Mod Organizer.

## Safety

- It never writes into the game folder (unless a setup asks for the game-run grass cache).
- It never brings a window to the front and never moves your mouse.
- It never ends a program it did not start. A program you start from Mod Organizer while a run goes (xEdit, BodySlide) is waited for, and a game it did not start is never closed.
- It never runs beside another run of itself, a running game or a Mod Organizer download.
- Before a run it also checks the PC: Mod Organizer and the runner started the same way (both normal, or both as administrator); no second Mod Organizer install open; the plugin limit (254 full plugins, 4096 light ones - `.esl` files and ESL-flagged plugins - counted the way the game counts); a Windows restart waiting for an update; running on battery; folders whose path is so long that a tool could pass Windows' 260-letter limit. It warns about folders that cause trouble - inside Program Files, kept in step by a cloud app, on a network drive - and about Windows' controlled folder access. It also warns when DynDOLOD's, Occlusion's or PGPatcher's PG_ plugin is not where its own guide says it loads.
- A tool it stops is stopped by the process it started, never by name.
- It never fights you in Mod Organizer: while you use the Mod Organizer the run works with, it waits instead of closing it under you; if your own Mod Organizer is open, it waits for it (up to 30 minutes); every mod you tick, untick or install during a run is kept as you left it (the outputs the run makes stay its own).
- A failed or stopped run leaves no empty output behind: an output it made that holds nothing but its meta.ini leaves the mod list, its folder moved into the run's backup.
- It works in any language. Windows' buttons are known by their ids and Mod Organizer's by where they stand; in another language Mod Organizer's close questions are answered by what it is doing, and a download or a program of yours is never closed under. The game's load boxes are read in its own words, from its own files. Mod Organizer's "lost a request" and "already running" boxes in another language are left for you and named at the wait's limit.
- Root Builder: a step allows for its build, and Mod Organizer is not closed before it has cleared its files. Settings offers our add-on, Root Builder Profiles, where you have Root Builder.
- A tool's update can rename or move what this program presses. The check says when a tool is newer than the version this release was proven with, and **Test my tools** in Settings opens each tool to the window a run presses and looks for what it would press, with nothing pressed.
- Settings also offers an entry in Mod Organizer's Tools menu, and an option to run the game steps in a small, muted window (your game settings go back after each step).
- An older output of the same tool still ticked is named before the run: a new output starts at the bottom of Mod Organizer's left pane, so an old copy higher up would win over it.
- It goes online for one thing only - a version number: at most once a day its own download page (Nexus or GitHub) is asked for its newest version (Settings can turn it off), and **Check its tools for updates** asks each tool's page. No account, no tracking. A bug report is a file you attach yourself.
- Built for long sessions: every process, Windows handle and web connection it opens is released, nothing it keeps in memory grows without a limit, and a leak test runs every loop it repeats thousands of times on every change.

## Mod Organizer and game troubles it handles

Each of these was met on a real setup; the runner deals with it by itself and says so in the run's log.

| trouble | what the runner does |
|---|---|
| Steam is not running | A Steam copy of the game needs it, or Mod Organizer waits on its "start Steam?" question. Steam is started first (quietly) and given time to sign in. |
| Two Mod Organizers start at once | A second copy started at the same moment (a download link, a click) shows "already running". When the runner itself started Mod Organizer that minute, the box is answered and the run goes on; a copy you started is left to you. |
| A game that died left a program behind | A crash reporter still running inside Mod Organizer's virtual folder can crash Mod Organizer's next start. The start waits up to 2 minutes for it to finish, then names it and stops - it never ends a program it cannot prove it started. |
| A download stuck as "unfinished" | A finished download whose `.unfinished` copy stayed beside it (the same bytes) is not taken as a download in progress. The check names it - clear its row in Mod Organizer's Downloads tab. |
| An SKSE plugin fails to load | Windows' "plugin failed to load" box before the game is up is answered **No** (the game goes on without that plugin) and the plugin is named in the log. |
| A mod's message box after a load | A box that opens while a save settles (a mod's notice, a perk reset) is answered like a load box; one that says another box will follow is waited for (up to 10 minutes). |
| A warm Bottled Shaders start | Its own "start-up pass over" line ends the compile watch early, so a start with nothing to compile does not sit 5 minutes at the main menu. |

## Troubleshooting

- **A problem inside one tool.** Run that tool by hand first. If it does the same, report it to that tool's author; if it only happens through this program, report it here.
- **Check (F5) names a problem.** Fix what it names; nothing has changed yet.
- **A step failed.** Its old output is back and the run's log says why: **History** > the run > **Open its folder** > `log.txt`.
- **The PC crashed mid-run.** Start the program and press **Put my profile back**.
- **The run finished but you want the old outputs back.** History > pick the run > **Undo this run** (only the last run that changed that profile or those outputs): each output and your mod and plugin lists go back as they were before it, the mods you ticked, unticked or installed since stay as you left them (a change of order goes back with the lists), and the run's outputs stay in its backup under `undone`.
- **A tool's settings look wrong.** Learn them again (Settings > the step > **Learn its settings**).
- **The shader cache rebuilds every run.** Settings > Shader caches; a rebuild only happens when the shader mod, its settings, a shader feature mod or the game changed. A compile at the save-to-play start means the cache was out of date.
- **A tool asks something the runner does not know.** The step stops and shows the question: answer it in the tool once (or learn its settings), then run again.
- **A tool never started.** The failure names what Mod Organizer showed and wrote in its log when it was asked to start it.
- **The game closed during an in-game step.** The failure names the crash log your crash logger wrote (Crash Logger, Trainwreck, .NET Script Framework).
- **Landscape Fixer did not start its run.** The failure quotes Landscape Fixer's own status line (no game folder, no profile ...); fix that in its window once, then run again.

**Bug reports:** History > pick the run > **Make a bug report** writes one zip with the run's logs, its setup and the versions of Windows, Mod Organizer, the game and each tool - your Windows user name and PC name masked. Attach it to an [issue](https://github.com/izzybinbizzy/Skyrim-Utility-Patcher/issues) or a post in the Nexus Bugs tab.

## Translating the window

A language is one file, `Languages\\<its name>.json` in the data folder: each English text and its translation. **Settings > THE WINDOW'S LANGUAGE > Make a language file** writes the texts the window shows now; press it again with other panels open to add theirs. What a file leaves out stays English, and text that changes with a run stays English too. Pick the language in Settings; it applies at the next start.

## Add-ons: for modders

You can add your patcher with one file in your own mod, with no code of yours loaded into the program. Put a `.json` file in a folder called `Skyrim Utility Patcher` in your mod's own folder:

```json
{
  "schema": 1,
  "name": "My Patcher",
  "author": "Your name",
  "page": "https://www.nexusmods.com/skyrimspecialedition/mods/00000",
  "program": "tools/MyPatcher.exe",
  "arguments": "--auto",
  "output": "My Patcher Output",
  "minutes": 30,
  "makes": "MyPatch.esp",
  "after": "synthesis"
}
```

- `name`, `author`, `program` and `output` are needed, and `schema` is 1.
- `program`: an `.exe` inside your mod, written from your mod's folder. It must run by itself and end by itself, with exit code 0 when it worked: a run has nobody at the PC. `arguments` are what it needs for that.
- `output`: names the mod your files go into, as every output is named (`My Patcher Output - My Profile`). What your tool writes through Mod Organizer lands in its overwrite folder, and goes from there into that mod.
- `makes` (optional): a file your tool must write, from the game's Data folder. A run without it counts as failed and the old output comes back.
- `minutes` (optional, 60 if left out): how long it may take.
- `before` / `after` (optional): the step it goes before or after, by its key (see The steps). If you name neither, it goes before TexGen, so the LOD tools see what it made.

The player sees what your file will start and allows it once in Settings > ADD-ONS, and is asked again if your file changes. **Check my add-on file** there, or `"Skyrim Utility Patcher.exe" addon-check <file>`, says in plain words what is wrong with it.

## Credits and license

The tools it runs belong to their authors; Skyrim Utility Patcher only starts the copy you downloaded and presses its buttons, and none of their files are in the download:

- DynDOLOD, TexGen and xLODGen - sheson
- PGPatcher - hakasapl and its contributors
- Landscape Fixer and TreeLODGen - Cl3mus
- ACMOS Road Generator - DoubleYou
- Faster NGIO Grass Cache - hanotak
- AnvilLOD - Julio005
- Synthesis - Noggog and the Mutagen team
- Pandora Behaviour Engine Plus - the Pandora team
- Wrye Bash - the Wrye Bash team
- DevBench - alandtse
- Mod Organizer 2 - the Mod Organizer 2 team

Landscape Fixer's source (Cl3mus, GPL-3.0) was read to follow it the way it works; nothing of its code is in the program. The window's accent brushes are generated from WPF's own theme files (MIT license, the .NET Foundation).

Ideas from other tools, each written fresh - no code of theirs is in it:

- PGPatcher (hakasapl, GPL-3.0) - an output holding only meta.ini counts as empty; the old output is touched only once everything else is ready.
- Cl3mus's tools (GPL-3.0) - the run order, and one dedicated output per tool.
- Synthesis (the Mutagen team, GPL-3.0) - its programs end with it, as Stop now ends every program a run started.
- DynDOLOD (sheson, its public help pages) - no generated output active while generating, and the clean-save rules.

Built on Microsoft .NET and System.Management (MIT). Skyrim Utility Patcher is GPL-3.0-or-later.
