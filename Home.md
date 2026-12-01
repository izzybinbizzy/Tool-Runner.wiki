# Tool Runner - the guide

Tool Runner runs the generators of a Mod Organizer 2 setup for Skyrim SE / AE (shader caches, DynDOLOD's clean save, Synthesis, PGPatcher, the LOD tools, Pandora and more) in the right order, unattended, and puts your profile back exactly as it was. This page is the full guide; the [README](https://github.com/izzybinbizzy/Tool-Runner#readme) is the short version.

**Contents:**
- [What a run does](#what-a-run-does)
- [Install and first run](#install-and-first-run)
- [The window](#the-window)
- [The steps](#the-steps)
- [The clean save and the final save](#the-clean-save-and-the-final-save)
- [Each tool's settings](#each-tools-settings)
- [Settings](#settings)
- [The setup file](#the-setup-file)
- [Command line](#command-line)
- [Where it keeps its files](#where-it-keeps-its-files)
- [Safety](#safety)
- [Troubleshooting](#troubleshooting)
- [If a start is refused or a run stops](#if-a-start-is-refused-or-a-run-stops)
- [Credits and license](#credits-and-license)

---

## What a run does

1. **Checks.** Every tool and setting is checked before anything changes: the tools are there, DynDOLOD is not unpacked over an older version and is in Expert mode, there is enough disk space, no game or download is running. A blocking problem stops the run with nothing changed.
2. **Preview.** It shows what will happen: the tools in order, every mod it switches off and why ("made by X", "replaced by X", "<plugin> needs <master> from <mod>"), the mods it replaces for good, when the game starts, about how long it takes, and the room it takes on each disk. Nothing changes until you press Start. **Dry run** (Ctrl+D) shows the same together with the check, with nothing started; a start that would be refused says why and what to do.
3. **Every output off.** The outputs of every step that will run are switched off before the first tool (plus every mod whose plugin needs one of them), so no tool ever reads an old output (the one from its last run or a later tool's).
4. **Each step in order.** For each step:
   - the old output is set aside in the run's backup;
   - the tool runs and is watched until it is done (or stuck);
   - its new output is filed into the step's output mod and switched on;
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
2. Start `Tool Runner.exe` by itself. Do not add it to Mod Organizer's Executables list: it closes and starts Mod Organizer itself between steps.
3. **New setup** (Ctrl+N): pick `ModOrganizer.exe`, its instance and the profile. The steps are found from the Executables list and put in the default order; a tool you do not have is left out. **Find my tools** says which tools the list holds, which are on your PC but not listed, and where to get the rest, and adds the ones it found to the list (with Mod Organizer closed). **Import a setup file** in the same box brings in a setup another player shared (Settings > Share this setup), for the Mod Organizer and profile picked in the box: its outputs are named after your profile, everything in it that would start a program on your PC is taken out, and what a step still needs (a program, a folder) is set in Settings - Check (F5) names it. A setup file put into the Setups folder by hand has nothing taken out: before the window starts anything of it (a run, a tool opened for its settings) a box lists what it starts on your PC (Mod Organizer, the setup's commands, each program a step names) and it goes on only once you allow it; the box comes back only when one of those is changed outside the window. Outputs are named `<output> - <profile>` (for example `DynDOLOD Output - My Profile`), so the outputs of each profile stay apart.
4. **Tools** (at the top): **Set it up** beside each tool, or **Set up each in turn** (see [Each tool's settings](#each-tools-settings)).
5. **Check** (F5). When it is clean, press **Dry run** (Ctrl+D) to see what a run would do, then **Start** (Ctrl+Enter).

The **GETTING STARTED** card in the window walks through the same steps until a setup has run once.

## The window

- **Left:** the steps, each with its tick, the last time it ran and how it went.
  - Right-click a step to run it alone, run from it, or run up to it.
  - Space switches the selected step on or off.
  - Alt+Up / Alt+Down moves it, or drag it to any place in the list (a line shows where it lands); an order that breaks the tools' own instructions is asked about first.
  - **Use old output** (under the list, or right-click): the step is not run and the output its tool made before stays in your game. A box says first exactly what that means for that tool: when it was made, what changed in your mods since, which tools of the run are built again before it, and what you would see in the game. It is refused when there is no old output, or when a plugin of it needs a master that is gone. The old output is switched off with the others and back on at that step's place, so the tools after it build on it.
- **Right:** the running step, its time left, the tool's own progress and plain messages.
- **Start and Stop:** always in the same place.
  - **Stop now** ends every program the run started at once and puts everything back (under a minute).
  - **Stop after this step** lets the step finish first.
- **When a run ends** it is summed up under its title: which steps finished, why one did not and what to do about it, what it built and how big, what took longest, and what to do next. The plain log ends with the same lines.
- **Safe to close:** the light at the bottom says so. Closing during a run stops the run cleanly first; a put-back, an undo or a tool opened from Settings is never cut off - the window waits and then closes by itself.
- **History** (Ctrl+H, or its button at the top of Settings): every past run with its steps, times, notes and log; **Open its folder**.
- **The log is colored:** green as planned, yellow a warning worth a look, red what failed or went off plan (a message box left to you, a step that failed).
- **History, Settings and Themes** open in separate windows that can be sized and moved, the main window usable beside them. The log can be hidden (the cards above take its room) or popped out (Ctrl+L) with Follow, Detailed, Wrap lines and Copy all.
- **Tools** (at the top): every tool of the setup you can set up (FasterNGIO among them when the grass step uses it), each set up once (**Set it up**, **Set up each in turn**); START shows this box by itself before a setup's first run. A Mod Organizer you have open stays open: the tool is started through it when it shows this setup's profile and nothing in the profile has to change, and always with **Keep MO2 open** on and its Tools menu entry; otherwise Mod Organizer closes first.
- **Run again from <step>:** shown when the last run failed or was stopped - starts it again at the step that did not finish; the steps before it are not run again.
- **Queue:** run several setups one after another. Tick them, put them in order, and choose whether a failed run ends the queue or the next setup starts anyway (a stopped run always ends it).
- **MO2 Changelog** (Ctrl+M, the History window's second view): every mod added to or removed from Mod Organizer, and in each profile every mod added, removed, ticked, unticked or moved (and into which section), with when and whether a run did it. **Look now** notes the current state.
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
| 3 | `synthesis` | Synthesis | Your saved Synthesis pipeline. |
| 4 | `landscapefixer` | Landscape Fixer | Before PGPatcher, xLODGen, TexGen and DynDOLOD (its author's order). It replaced SnowFixer and AutoBlend, which are not supported. |
| 5 | `pgpatcher` | PGPatcher | Before TexGen, TreeLODGen and DynDOLOD. |
| 6 | `xlodgen` | xLODGen | Terrain LOD, before DynDOLOD. |
| 7 | `acmos` | ACMOS Road Generator | Paints roads into the terrain LOD xLODGen just made. |
| 8 | `grass` | Grass cache | Faster NGIO, or the game itself. A current grass cache comes before grass LOD. |
| 9 | `treelodgen` | TreeLODGen | Before TexGen. |
| 10 | `texgen` | TexGen | Before DynDOLOD / AnvilLOD. |
| 11 | `dyndolod` | DynDOLOD | After every other patch. |
| 11 | `anvillod` | AnvilLOD | In place of DynDOLOD. With both in Mod Organizer's Executables list a new setup switches DynDOLOD's step on and AnvilLOD's off; tick the one you use - the two together are refused. |
| 12 | `pandora` | Pandora Behaviour Engine+ | |
| 13 | `playsave` | Final save | Off in a new setup. |

A step whose tool sits idle for the setup's idle time (2 minutes) is checked: if it is done, the step goes on; if its window asks a question the runner knows, it is answered; an unknown question stops the step and shows its text. A box of a tool or of Mod Organizer that it does not know is never pressed: the step names what was on screen.

**Pop-ups in the game:** for as long as a run's game is open, every message box the game shows is found within seconds and closed, whatever the step is doing: a known one with its right answer, an unknown one with the button that takes nothing on (its cancel, else a declining word, else its last) and named in the run's notes. A setting leaves unknown ones to you instead.

**Order rules.** Moving a step so that one of these breaks opens a warning with the reason:
- clean save before xLODGen;
- Synthesis before DynDOLOD;
- Landscape Fixer before PGPatcher and DynDOLOD;
- PGPatcher before TexGen, TreeLODGen and DynDOLOD;
- xLODGen before ACMOS and DynDOLOD;
- the grass cache before TexGen and DynDOLOD;
- TreeLODGen before TexGen;
- TexGen before DynDOLOD and AnvilLOD;
- DynDOLOD before the final save.

## The clean save and the final save

dyndolod.info's Help/Clean-Save explains when a clean save is needed. It says there is no need for one when only updating existing DynDOLOD plugins and Occlusion.esp, which is why the clean save is off in a new setup.

**New game:** the tick beside **START**. Tick it when you will start a new character after the run: a new game has no save to keep clean, so the clean save and the final save are left out of every run while it is ticked (their rows say so, and the preview lists them as left out). Untick it once you play on an existing save again. It is kept in the setup.

**Clean save, with DevBench:**
1. Your newest save is loaded (never one the runner made) and left for a full minute.
2. DynDOLOD is switched off through DynDOLOD's menu call, then 30 seconds.
3. You are taken off a horse and out of a fight. A werewolf or vampire lord form, a dragon in flight, a conversation, a menu or a scene is waited out first; a form or a mount that does not end stops the step and says so.
4. Where you stand is noted, and you and your followers go to the QASmoke test cell.
5. It saves there and the game closes.
6. Every old output is switched off.
7. That save is loaded past its missing-file warnings, left a full minute, and saved again. This is the clean save the rebuild starts from.

Only DynDOLOD's *generated* output is switched off; DynDOLOD DLL NG, its Resources and every other DynDOLOD mod stay on.

**Final save:**
1. The clean save is loaded with every new output on and left a full minute.
2. You and your followers are taken back to the spot you stood on.
3. DynDOLOD is switched on again.
4. It saves as `Tool Runner - ready to play`. Load that final save.

**Without DevBench**, both are guided: the window says each in-game step ("note exactly where you are", "go back to the place you noted") and waits for **Done**.

**Shaders:** a run builds its shader cache once, in its first step, and every later game start of that run reads it; the wait before a load asks the shader mod itself whether it is done. The game never loads a save while its shaders compile, and shaders compiled at a later start are reported in the log and the run's notes. Only the part of the shader mod's settings that decides which shaders exist ("Disable at Boot") counts as a change - the game rewrites the rest by itself.

## Each tool's settings

The runner never draws a tool's options itself. Instead:

- **Learn settings (opens the tool)**, or **Tools** at the top: the tool opens through Mod Organizer, you set it up the way you always do and close it. The runner keeps every settings file the tool changed (in the tool's folders, in Mod Organizer's overwrite, and where a tool saves outside its folder: Landscape Fixer's file for this Mod Organizer instance in the app-data folder, xLODGen's LOD options in xEdit's settings file beside the game's plugins.txt; Mod Organizer's own record of a mod, its meta.ini, never). Pandora saves the patches you tick when a Launch has finished; a run gives it the newest of those it finds (the ones kept here, the last run's, the ones it saved building into the game's Data). Before each run of that step those files are put in place, and after it they go back to what they were, also after a failure or a crash.
- **To change a setting**, learn it again.
- FasterNGIO keeps its window's choices in `%LOCALAPPDATA%\FasterNGIO\settings.ini`, which its command line does not read: a run passes each choice (placement, rejection, empty cells, the blade cap, model geometry, seasons, worldspaces) as its command-line option, before the step's own FasterNGIO arguments.
- TexGen and DynDOLOD keep their window's values in no file; their values are read off the tool's debug log instead, and a run notes any value that differs from what was learned.
- **Find the mods it is built from** (LOD steps): the mods in your profile that change grass, trees or landscape, each with its Mod Page, plus the LOD tool's help pages. On a Community Shaders setup, dyndolod.info's Community Shaders page comes first. The runner never guesses another author's values.
- **Check tools for updates:** each tool's newest version from Nexus or GitHub. **Mod Page** opens it in your browser; the runner downloads and installs nothing.

## Settings

| setting | what it does | default |
|---|---|---|
| Shader caches | rebuild when changed / every run / never | when changed |
| Idle time | minutes a tool may sit with no work before it is checked | 2 |
| Game pop-ups | a pop-up of the game that the run does not know is closed at once and named in the log and the run's notes - or left to you, and the step stops when you do not answer | closed |
| Box wait | seconds a box of the game left to you may stay open before its step stops | 60 |
| Directory cache | Cached Recursive Directory Walk with its question off: a new cache at the game starts of the run after it changed the game's files, at every start, or never (you are only told its cache is old); the mod's setting is put back after each step | after a change |
| Check for updates | the Check button (F5) also asks each tool's page and the program's own for a newer version | on |
| Free disk space needed (GB) | GB a run needs before it starts | 20 |
| Do not start a run that will not fit on the disk | the room a run takes is worked out per disk from each output's size when it was last built (one more copy of every output it remakes, where its tool writes it and where its old one is kept); a run that will not fit is not started. Off: it is only told | on |
| Alerts | notification, sound, taskbar flash | on, on, off |
| Commands before / after a run (Settings > Command line) | commands run before the run starts (must succeed) and after it ends | none |
| Preview before a run | the what-will-happen box | on |
| Backups to keep | runs whose old outputs stay in the backups folder (0 = all); below it, how much room they take and **Keep only the newest now** | 5 |
| Lower priority | the tools run at a lower priority, so the PC stays smoother | off |
| Reminders | while a step waits for you in the game, a reminder every so many minutes | off |
| Character to load | the character whose saves the game steps load, picked from the characters of this profile's saves (or the most recent save of any character); a save of another character is never loaded - a named one is refused with both names, an earlier clean save of another character is passed over | your newest save |
| MO2 Changelog | profiles and mod-name beginnings to leave out of that view | none |
| Share this setup | writes a copy another player can import: steps and options, with every path of your PC, its Mod Organizer and backup folder and its before / after commands taken out (names masked, in the file name too); a PGPatcher settings set it names is listed for the other player to make | - |
| New versions of this program | at most once a day, when the window opens, its download page is asked for the newest version; a newer one shows a bar with its download page and **Not now** | on |
| Themes (Ctrl+T, or its button at the top of Settings) | eleven looks, light and dark, each a card in the theme's colors, with High contrast and a color-blind safe look; one click uses a look at once in every window. **New theme from the one in use** writes a copy into the Themes folder to change (every value says where it shows) - the title bar, border and error box take its colors too (Windows 11). The text size is there as well | white and blue |

## The setup file

Each setup is a JSON file in `Tool Runner Data\Setups\`. The window writes it; you rarely need to open it. Unknown keys are kept as they are.

**Top level:**

| key | meaning |
|---|---|
| `name` | the setup's name |
| `mo2.exe`, `mo2.instance`, `mo2.profile` | Mod Organizer, its instance folder, the profile to run |
| `backups`, `scratch` | where old outputs are kept and where tools write before their output is filed |
| `outputPattern` | how outputs are named (`{output} - {profile}`) |
| `shaderRebuild` | `whenChanged`, `always` or `never` |
| `idleMinutes`, `minFreeGb`, `keepBackups`, `diskForecastStops` | the settings above |
| `alerts` | `notification`, `sound`, `flash` |
| `beforeRun`, `afterRun` | commands, one per line |
| `lodOutputs` | LOD output mods switched off before the first step, with the steps' own outputs (Settings > Run) |
| `placement` | where the tools' plugins stand in the plugin list after a run: a list of `[plugin, place]`, the place `last_master`, `after:<plugin>` or `end` (a new setup: `PGPatcher.esp` below the last master, `DynDOLOD.esm` below it, `DynDOLOD.esp` and `Occlusion.esp` at the end). Change or empty it in Settings > Run |
| `placeAfter` | the place a plugin gets when a run first ticks it: `{ "plugin": "the plugin it goes below" }` (Settings > Run) |
| `gameFolderWrites` | false: nothing is written into the game folder (the game-run grass cache needs NGIO's PrecacheGrass.txt there, so that route asks for true) |
| `steps` | the steps in order: `step` (its key), `on`, `settings` |

**Step settings most steps share:**

| key | meaning |
|---|---|
| `executable` | the tool's title in Mod Organizer's Executables list |
| `args` | extra arguments for the tool |
| `output_mod` | the mod its output is filed into |
| `output_dir` | where the tool writes before the output is filed |
| `deadline_min` | the longest the step may take (the two save steps have no limit of the whole step: their waits are separate settings) |
| `disable_during` / `enable_during` | mods switched off / on while this step runs |
| `replaces` | mods its output replaces for good (switched off at the end) |
| `worldspaces` | (xLODGen, DynDOLOD) the worldspaces, or `all` |
| `min_files` | the fewest files that count as a result |
| `image` | the tool's program file name, when it is not the one its entry in Mod Organizer names |
| `settings_dirs` | more folders the tool keeps settings in (for Learn settings) |
| `nexus_id` | the number of the tool's Nexus page, for the update check |

Every one of these, and of the settings below, can be set on the step's page in Settings: one the setup's file does not hold yet is listed there with the default the step uses.

**Step-specific settings** (the default in brackets):

| step | keys |
|---|---|
| `shaders` | `caches` (each: `shader_mod`, `output_mod`, optional `settings_mod`), `launch_executable`, `build_for_off` (off), `on_crash` (ask, restart or stop), `crash_wait_min` (30), `max_restarts` (3), `idle_s` (45), `quiet_min` (5), `sanity_min` (3: stop when the shader mod shows no sign of running), `settle_s` (30, before the game is closed) |
| `cleansave` | `interior_cell` (QASmoke), `wait_s` (60), `dyndolod_wait_s` (30), `dyndolod_off`, `save` (a save to load instead of your newest), `settle_s` (10, after the teleport), `launch_executable` |
| `playsave` | `launch_executable`, `save` (the save to start from when the run made no clean save), `wait_s` (60), `dyndolod_wait_s` (30), `settle_s` (10, after the teleport) |
| the save steps | `start_min` (8: the game start's limit), `compile_watch_s` (300) and `compile_max_min` (90): the watch for a shader compile before a save is loaded |
| every game step | `max_offers` (3) and `offer_wait_min` (30): how often Faster Archives may close the game for its offer, and how long its window may wait for a choice |
| `grass` | `by` (`fasterngio` or `game`), `fasterngio_exe`, `fasterngio_args` (--world all), `stall_min` (10); the game route: `first_start_min` (5), `stuck_min` (20), `max_restarts` (15), `max_idle_restarts` (3) |
| `pgpatcher` | `settings` (a settings set beside the setup), `pglite_check` (off), `live_settings` and `pgpatcher_mod` (where PGPatcher's own settings file is, when it is not beside its program) |
| `synthesis` | `build_min` (15), `exe_path` |
| `landscapefixer` | `tool_writes` (the mod Landscape Fixer itself writes into - "LandscapeFixer Output" in a new setup; its files move into the step's output mod after the run), `min_files` (3) |
| `acmos` | `reads` (the LOD folder it paints), `then_move_to_mod`, `hidden` (false: it runs in the open instead of where it never shows), `roads` (the road set, by ACMOS's own name), `exe` |
| `treelodgen` | `exe`, `dyndolod` (DynDOLOD's folder), `preset` (DynDOLOD's preset file), `extra_args` |
| `texgen`, `dyndolod` | `start_buttons` (the words on its start button, when they are not "Start"); `dyndolod` also `preset`, `no_terrain_underside` (off) |
| `anvillod` | `exe`, `dyndolod`, `preset` (high), `skse_dll` (1170), `extra_args` |

## Command line

The window is not needed for any of these:

```
"Tool Runner.exe" run --setup <file> [--only <step> | --from <step> | --until <step>]
"Tool Runner.exe" retry --setup <file>              the last run again, from the step that did not finish
"Tool Runner.exe" queue --setup <file> --setup <file> ... [--keep-going]   several setups, one after another
"Tool Runner.exe" check --setup <file>              the checks Start runs, nothing changed
"Tool Runner.exe" preview --setup <file> [--only <step> | --from <step> | --until <step>]   what a run would do, nothing changed
"Tool Runner.exe" dryrun --setup <file> [--only <step> | --from <step> | --until <step>]   everything a start would meet and then do; nothing started
"Tool Runner.exe" status [--setup <file>]           what is going right now
"Tool Runner.exe" catalog                           everything it refuses or fails on: its code, what it means, what to do
"Tool Runner.exe" lod --setup <file> --step <step>  the mods a LOD step is built from
"Tool Runner.exe" updates --setup <file>            the tools' newest versions
"Tool Runner.exe" restore [--setup <file>] [--late-start-settled]   put back a run that did not finish (--late-start-settled: a start
                                                    of Mod Organizer Windows never answered has settled - the window asks this itself)
"Tool Runner.exe" undo --setup <file>               undo the setup's last run
"Tool Runner.exe" tools --mo2 <ModOrganizer.exe> [--instance <folder>] [--add]   which tools it finds; --add puts the found ones in the list
"Tool Runner.exe" test-tools --setup <file>          each tool opened to the window a run presses; nothing pressed
"Tool Runner.exe" addon-check <file>                 what is wrong with an add-on file, in plain words
"Tool Runner.exe" stop                              stop the running run now (safely)
"Tool Runner.exe" stop-after                        stop it after the running step
"Tool Runner.exe" changes --setup <file> [--look]   the MO2 Changelog (--look: look now first)
"Tool Runner.exe" import --file <setup file> [--name <name>]   a setup file brought into the Setups folder (as New setup > Import a setup file does)
"Tool Runner.exe" bugreport [--setup <file>]        one zip for a bug report (that setup's last run), names masked
"Tool Runner.exe" share --setup <file> [--out <folder>]   a copy of the setup to share (paths and commands taken out)
```

Steps are named by their keys (see [The steps](#the-steps)). Exit codes:

| code | meaning |
|---|---|
| 0 | finished / clean / (`dryrun`) it would start / (`status`) nothing is going |
| 1 | failed / refused / (`status`) a run was cut off and its profile is not back |
| 2 | stopped |
| 3 | wrong arguments - also an option the command does not have, or one typed without what it names: nothing runs |
| 4 | (`updates`) a tool has a newer version |
| 5 | (`status`) a run is going |

**For scripts:** `--json` after `run`, `retry`, `check`, `preview`, `dryrun`, `status`, `catalog`, `updates`, `changes` or `tools` prints one JSON object and nothing else. Every object carries `"schema": 1`, `"program"` and `"command"`; names are only ever added under the same schema number. Times are local (`2026-11-12T21:02:10`), sizes are bytes, a step is named by its key and its plain name. A finding that stops a run carries its `code`, what it `means` and its `todo`. `status` gives `state` (`idle`, `running`, `waiting`, `finishing` or `interrupted`), `safeToClose`, the `run` with every step, and the `lastRun`. A command that cannot be carried out answers `{"error": "..."}` with exit code 3.

## Where it keeps its files

`Tool Runner Data` beside the exe, or `%LOCALAPPDATA%\Tool Runner` when that folder cannot be written. Settings > **Keep data through updates** moves it into `%LOCALAPPDATA%\Tool Runner` for good, so every copy of Tool Runner - also a new version unzipped elsewhere - uses it:

- `Setups\` - your setups
- `Runs\<run>\` - each run's record (`journal.json`), its `log.txt` and the load-order files from before it; `Runs\current log.txt` mirrors the running run's log
- `Backups\` - each run's old outputs (the last 5 runs)
- `Scratch\` - tools' working output before it is filed
- `Themes\` - `Theme template.json` and your themes
- `Languages\` - added or corrected language files
- `MO2 Changes\` - the MO2 Changelog's history (the last 10,000 changes)
- `Bug reports\` - the zips **Bug report** writes (the newest 10 stay)
- `crash.txt` - what went wrong inside the program itself, kept to half a megabyte (older notes move to `crash (older).txt`)
- `Shared setups\` - the copies **Share this setup** writes
- `new version.json` - when it last asked for the newest version, and a version you set aside
- `window.json` - the size of the window and of its pop-out windows, and whether the log is hidden

Each setup keeps its newest 100 run records, and `output sizes.json` beside the setups remembers how big each output was when it was last built (the forecast of the room a run takes reads it). FasterNGIO's grass route needs a folder path with no space, so it works in `ProgramData\ToolRunner`.

To remove the program: Settings > **Remove program data** sends all of this (and its run backups and its ProgramData folder) to the Recycle Bin after a list of exactly what goes - your setups kept if you want; then delete the program. The output mods stay in Mod Organizer.

## Safety

- It never writes into the game folder (unless a setup asks for the game-run grass cache).
- It never brings a window to the front and never moves your mouse.
- It never ends a program it did not start. A program you start from Mod Organizer while a run goes (xEdit, BodySlide) is waited for, and a game it did not start is never closed.
- It never runs beside another run of itself, a running game or a Mod Organizer download.
- Before a run it also checks the PC: Mod Organizer and the runner started the same way (both normal, or both as administrator); no second Mod Organizer install open; the plugin limit (254 full plugins, 4096 light ones - `.esl` files and ESL-flagged plugins - counted the way the game counts); a Windows restart waiting for an update; running on battery; folders whose path is so long that a tool could pass Windows' 260-letter limit. It warns about folders that cause trouble - inside Program Files, kept in step by a cloud app, on a network drive - and about Windows' controlled folder access. It also warns when DynDOLOD's, Occlusion's or PGPatcher's PG_ plugin is not where that tool's guide says it loads.
- A tool it stops is stopped by the process it started, never by name.
- A setup file put into the Setups folder by hand (from a guide, from another player) shows what it starts on your PC - Mod Organizer, the setup's commands before and after a run, each program a step names - once, before anything of it runs from the window (a run, a queue, a tool opened for its settings, Test my tools). It runs only once you allow it, and is asked about again only when one of those changes outside the window. A setup made or imported in the window is yours and is not asked about; one brought in with **Import a setup file** has all of that taken out.
- It never fights you in Mod Organizer: while you use the Mod Organizer the run works with, it waits instead of closing it under you; if a Mod Organizer the run did not start is open, it waits for it (up to 30 minutes); every mod you tick, untick or install during a run is kept as you left it (the run switches only the outputs it makes).
- A failed or stopped run leaves no empty output behind: an output it made that holds nothing but its meta.ini leaves the mod list, its folder moved into the run's backup.
- It works in any language. Windows' buttons are known by their ids and Mod Organizer's by where they stand; in another language Mod Organizer's close questions are answered by what it is doing, and a download or a program of yours is never closed under. The game's load boxes are read in the game's words, from the game's files. Mod Organizer's "lost a request" and "already running" boxes in another language are left for you and named at the wait's limit.
- Root Builder: a step allows for its build, and Mod Organizer is not closed before it has cleared its files. Settings offers our add-on, Root Builder Profiles, where you have Root Builder.
- A tool's update can rename or move what this program presses. The check says when a tool is newer than the version this release was proven with, and **Test my tools** in Settings opens each tool to the window a run presses and looks for what it would press, with nothing pressed.
- Settings also offers an entry in Mod Organizer's Tools menu, and an option to run the game steps in a small, muted window (your game settings go back after each step).
- An older output of the same tool still ticked is named before the run: a new output starts at the bottom of Mod Organizer's left pane, so an old copy higher up would win over it.
- It goes online for one thing only - a version number: at most once a day Tool Runner's download page (Nexus or GitHub) is asked for its newest version (Settings can turn it off), and **Check tools for updates** asks each tool's Mod Page. No account, no tracking. A bug report is a file you attach yourself.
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
| A warm Bottled Shaders start | Bottled Shaders' "start-up pass over" line ends the compile watch early, so a start with nothing to compile does not sit 5 minutes at the main menu. |

## Troubleshooting

- **A problem inside one tool.** Run that tool by hand first. If it does the same, report it to that tool's author; if it only happens through this program, report it here.
- **Check (F5) names a problem.** Fix what it names; nothing has changed yet. Whatever stops a start or a run says what to do about it and carries a code - see [If a start is refused or a run stops](#if-a-start-is-refused-or-a-run-stops).
- **A step failed.** Its old output is back and the run's log says why: **History** > the run > **Open its folder** > `log.txt`.
- **The PC crashed mid-run.** Start the program and press **Put my profile back**.
- **The run finished but you want the old outputs back.** History > pick the run > **Undo this run** (only the last run that changed that profile or those outputs): each output and your mod and plugin lists go back as they were before it, the mods you ticked, unticked or installed since stay as you left them (a change of order goes back with the lists), and the run's outputs stay in its backup under `undone`.
- **A tool's settings look wrong.** Set it up again (**Tools** at the top > **Set up again**, or Settings > the step > **Learn settings**).
- **The shader cache rebuilds every run.** Settings > Shader caches; a rebuild only happens when the shader mod, its settings, a shader feature mod or the game changed. A compile at the final save's start means the cache was out of date.
- **A tool asks something the runner does not know.** The step stops and shows the question: answer it in the tool once (or learn its settings), then run again.
- **A tool never started.** The failure names what Mod Organizer showed and wrote in its log when it was asked to start it.
- **The game closed during an in-game step.** The failure names the crash log your crash logger wrote (Crash Logger, Trainwreck, .NET Script Framework).
- **Landscape Fixer did not start its run.** The failure quotes Landscape Fixer's own status line (no game folder, no profile ...); fix that in its window once, then run again.

**Bug reports:** History > pick the run > **Bug report** writes one zip with the run's logs, its setup and the versions of Windows, Mod Organizer, the game and each tool - your Windows user name and PC name masked. Attach it to an [issue](https://github.com/izzybinbizzy/Tool-Runner/issues) or a post in the Nexus Bugs tab.

## If a start is refused or a run stops

The window, the logs and the command line say what was found and what to do, with a code to quote in a bug report. These are all 101 of them (`"Tool Runner.exe" catalog` prints the same list). A tool's own documented errors (out of memory, a missing master, a broken grass cache file ...) are explained the same way, with the tool's help page.

**A start that was refused (nothing was touched)**

| code | what it means | what to do |
|---|---|---|
| TR-101 | Only one run, put-back or look at a tool goes at a time. | Wait for the run that is going, or stop it in the window (Stop now), then start again. |
| TR-102 | The setup file is damaged or is not a setup. | Open Settings and save the setup again, or bring back a copy from the data folder's "Setup backups". A file edited by hand must stay valid JSON, with no name written twice in one place. |
| TR-103 | The record of the last run cannot be read, so the program cannot tell whether your profile was left half switched. | Look at your profile in Mod Organizer: are the outputs you expect ticked? Then move that run's folder out of the Runs folder and start again. |
| TR-104 | Another program holds the last run's record for a moment (an antivirus, a backup tool). | Try again in a moment. If it keeps happening, leave the program's data folder out of what that other program scans. |
| TR-105 | An earlier run was cut off (a crash, a power cut, the PC switched off) and outputs may still be off. | Press "Put my profile back" at the top of the window (command line: restore). Nothing new starts until that is done. |
| TR-106 | The save steps are left out while the setup is set to a new game. | Untick "New game" beside START to run the clean save or the final save. |
| TR-107 | The step asked for is switched off in this setup, is not in it, or is set to use its old output. | Tick the step in the list (and press "Build it again" for it there), or name one of the steps the message lists. |
| TR-108 | The run was asked to go from a step to one that comes before it. | Name the earlier step first, or move the steps in the list. |
| TR-109 | Something the check must read could not be read (a drive that is not there, a folder with no access). | Read the reason in the message, make that drive or folder reachable, and press Check (F5) to see that it now passes. |
| TR-110 | The setup points at a Mod Organizer that is not there (moved, renamed, or on a drive that is not plugged in). | Open Settings and set Mod Organizer's program and its instance folder again, or make a new setup (New setup). |
| TR-111 | The setup is missing a folder or names one that is not a whole path on this PC. | Open Settings, fill it in with a whole path (like D:\Modding\Backups), and save. |
| TR-112 | The setup has nothing to run. | Tick at least one step in the list (for a new game the two save steps are left out, so tick a tool as well). When every ticked step uses its old output, select one of them and press "Build it again" under the steps: a step set to use its old output does not run. |
| TR-113 | The setup's step list holds a step twice, or one that Landscape Fixer replaced. | Make a new setup for the profile (New setup), or take the named step out of the setup file. SnowFixer and AutoBlend were replaced by Landscape Fixer. |
| TR-114 | A setting that must be a mod's name holds a path or a character Windows does not allow in a folder name. | Open Settings and give the step a plain mod name there (one folder name, no \ / : or ".."). A setup file from someone else is brought in with New setup > Import a setup file (or the import command), which checks this. |
| TR-115 | The run's own folder could not be written (the disk is full, or the data folder lost its access). | Free some room on the disk the program's data folder is on, or move the program to a folder you may write in, then start again. |
| TR-116 | A command this setup runs before or after a run failed. | Open Settings > Command line (the commands before and after a run), run that command yourself in a command window to see what it says, and fix or remove it. |
| TR-117 | The run stopped before it switched anything: your mods are as they were. | Read the reason after it. Nothing needs putting back - fix that and start again. |
| TR-118 | The setup's list of plugin places has an entry that is not a plugin with its place. | Open Settings > Run > Plugin places after a run and give each entry a plugin and its place, like ["MyPatch.esp", "after:Skyrim.esm"] (the place is last_master, after:<plugin> or end), or take that entry out. |
| TR-119 | PGLite is ticked, so the PGPatcher step was switched off, and the setup file would not take that change. | Close any program that has the setup file open (an editor), make sure the data folder may be written, then start again. |
| TR-120 | The name inside the setup file holds a folder part or a character Windows does not allow in a folder name; the run's own folder is named after it. | Open Settings and give the setup a plain name, or bring a setup file from someone else in with New setup > Import a setup file (or the import command), which gives it one. |
| TR-121 | A run of this setup is on record with the very second this one began. The PC's clock was set back, or it is the hour a daylight-saving change repeats. | Start again in a moment: the run's folder is named by its start time, and an earlier run's record is never written over. |

**The check before a run: the PC, Mod Organizer, the game**

| code | what it means | what to do |
|---|---|---|
| TR-201 | The profile this setup was made for is no longer in Mod Organizer (renamed or deleted). | Rename the profile back, or make a new setup for the profile you use now (New setup). |
| TR-202 | The program is running as one of Mod Organizer's own executables, where it cannot close and open Mod Organizer. | Close it and start it from Tool Runner.exe or a shortcut to it. (Mod Organizer's Tools menu entry is fine: that one starts it by itself.) |
| TR-203 | Skyrim (or its launcher) is open, and the tools and the in-game steps need the game closed. | Close the game, then start again. |
| TR-204 | Mod Organizer is in the middle of a download, and closing it would cut the download off. | Let the download finish (or pause it in Mod Organizer's Downloads tab), then start again. |
| TR-205 | A disk the run writes to has less room than the run needs for its new outputs and for the old ones it keeps. | Free room on that disk, or remove old run backups (Settings > Backups > Keep only the newest now), or point the backups or a tool's output folder at a roomier disk. The floor is "Free disk space needed (GB)" in Settings > Run; with "Do not start a run that will not fit on the disk" switched off there the forecast is only told. |
| TR-206 | The setup names a step this version of the program does not have. | Update the program, or untick that step. |
| TR-207 | A file the step's check needs is locked or missing, or one of its settings holds the wrong kind of value. | Read the file or setting named after it; close the program that holds the file, or correct the setting in Settings > Steps. |
| TR-208 | Steam is changing the game's files right now. | Wait until Steam has finished, then start again. A new game version needs a matching SKSE and plugins before the in-game steps can work. |
| TR-209 | A Mod Organizer is open that Windows will not let this program look at or close (started as administrator, or by another Windows user). | Close that Mod Organizer yourself, or start both programs the same way (both normally, or both as administrator), then start again. |
| TR-210 | Mod Organizer is marked "Run this program as an administrator" and this program is not. | Right-click ModOrganizer.exe > Properties > Compatibility and untick it, or start this program as administrator too. |
| TR-211 | A second Mod Organizer install is open, and a tool could be started in the wrong one. | Close the other Mod Organizer, then start again. |
| TR-212 | More plugins are switched on than the game can load. | Untick plugins you do not need, or make small ones light (ESL-flag them with xEdit where they allow it), until you are under the limit. |
| TR-213 | The Mod Organizer this setup points at is set up for another game (Skyrim VR, Enderal, the 2011 Skyrim, Fallout). | Tool Runner works with Skyrim Special Edition and its Anniversary Edition (Steam and GOG). Point the setup at the Mod Organizer instance of that game: Settings > Setup. |
| TR-214 | Mod Organizer's settings name no game folder, or one that is gone (the game moved, a drive not plugged in). | Open Mod Organizer and let it find the game again (it asks at its start when the folder is gone), close it, then press Check (F5). |
| TR-215 | Windows has not yet answered a start of Mod Organizer the run asked it for, or the Mod Organizer the run worked in has moved - so your profile is not written now. | Wait the few minutes the message names, then press "Put my profile back" again. If Mod Organizer moved, put it back where it was (or start it once from there), then press it again. |
| TR-216 | The disk took no write - neither the run's record nor its backup folder - so the mods and plugins you changed in Mod Organizer during the run could not be kept safe before the profile is put back. The profile is left as it is, with your changes in it. | Free some room on the disk Tool Runner keeps its data on (and the one the backups go to), then press "Put my profile back". |
| TR-217 | The disk took no write to the run's record, so a start of Mod Organizer could not be noted there first. Tool Runner does not start Mod Organizer without that note: after a crash, the put-back would not know a Mod Organizer could still come up. | Free some room on the disk Tool Runner keeps its data on, then start the run again (or press "Put my profile back" if it offers to). |
| TR-218 | A run asked Windows to start Mod Organizer and Windows never answered. Nothing on the PC can tell whether that start will still come, so the profile is put back only once you say it has settled. | Look whether Mod Organizer came up. Then press "Put my profile back" and answer its question (on the command line: restore --late-start-settled); a Mod Organizer that is open is closed before anything is written. |
| TR-219 | What you changed in Mod Organizer during a run was kept in a file in the run's backup folder, and that file does not read now (it is in use, locked by another program, or damaged). It may hold your newest changes, so the profile is left as it is, with your changes in it. | Close any program that has the file open (an editor, a backup or sync tool), then press "Put my profile back" again. If the file stays unreadable, make a bug report (Help) and keep the run's backup folder as it is. |

**The check before a run: a step's settings and its tool**

| code | what it means | what to do |
|---|---|---|
| TR-301 | A step has no place to put what it makes. | Open Settings > Steps, pick the step, and fill in its output mod (and its output folder where it has one). A new setup fills these in by itself. |
| TR-302 | A tool's output folder is one of Mod Organizer's own folders, the game's folder, the tool's program folder, a whole drive, or a folder you or Windows keep other things in. | Give the step a separate empty folder outside those (Settings > Steps > Tool output folder). |
| TR-303 | The tool is not in Mod Organizer's Executables list under the name the setup uses, or its entry points at a file that is gone. | Add or correct the tool in Mod Organizer (the gears button > Executables), or let the program add it: New setup > Find my tools. Then press Check (F5). |
| TR-304 | A tool this step starts directly is not where the setup says. | Open Settings > Steps and set the path of the tool's program; download the tool from its Mod Page if you do not have it (Settings > Tools > TOOL UPDATES opens each page). |
| TR-305 | The clean save needs one of your saves, and this profile has none. | Tick "New game" beside START if you will start a new character, or make a save in the game first. |
| TR-306 | Making the grass cache with the game itself needs a file in the game folder, and this setup does not allow writing there. | Use FasterNGIO for the grass step (Settings > Steps > Grass cache), or switch on Settings > Game steps > "Allow writing into the game folder". |
| TR-307 | The shader cache step names shader mods this profile does not have. | Untick the Shader caches step for this profile, or correct its shader mods in Settings > Steps. |
| TR-308 | A step's setting holds a word it does not know. | Open Settings > Steps and pick one of the words the message lists. |
| TR-309 | DynDOLOD starts in its wizard, and the step needs its Expert window. | Open DynDOLOD_SSE.ini in DynDOLOD's own folder (Edit Scripts\DynDOLOD), set Expert=1, save, and press Check (F5). |
| TR-310 | PGPatcher's saved settings do not match this profile. | Learn PGPatcher's settings again (Settings > Steps > PGPatcher > Learn settings), or tick / untick PGLite in Mod Organizer to match. |
| TR-311 | An add-on step's file is missing, changed, or its mod is switched off. | Tick the add-on's mod in Mod Organizer and look at the add-on again in Settings > Tools > ADD-ONS; allow it only if you trust what it starts. |
| TR-312 | A mod this step names is not in this profile's mod list. | Install the mod or correct its name: in Mod Organizer, or in Settings > Steps where the step names it. |
| TR-313 | A new DynDOLOD was unpacked over the old one, which its author says not to do: TexGen then refuses to start. | Unpack the new version into a new, empty folder (dyndolod.info/Updating), copy your preset and settings files over, point Mod Organizer's Executables entries at it, and press Check (F5). |
| TR-314 | TreeLODGen makes models only DynDOLOD's Ultra tree LOD uses, and the preset has it off. | Tick Ultra in DynDOLOD's window and save the preset again, or untick the TreeLODGen step. |
| TR-315 | The step is set to change DynDOLOD's saved preset, and that file is not where the setting says. | Save a preset from DynDOLOD's window and name it in Settings > Steps > DynDOLOD, or switch the step's terrain underside option off. |
| TR-316 | AnvilLOD reads DynDOLOD's rule files and does not know where DynDOLOD is. | Set DynDOLOD's folder in Settings > Steps > AnvilLOD. |
| TR-317 | FasterNGIO runs through a command line, and its program path or its arguments hold a character that command line would read as a command. | Take that character out of FasterNGIO's arguments (Settings > Command line, under STEPS > GRASS CACHE), or move FasterNGIO to a folder whose path has none of & / < > ^ " and set its program again (Settings > Steps > Grass cache). |
| TR-318 | ACMOS is started with its road set and its LOD folder between quote marks, and one of them holds a quote mark too. | Open Settings > Steps > ACMOS Road Generator and take the quote mark out of the road set's name or the terrain LOD folder. |
| TR-320 | A step is set to use the output its tool made before, and that output mod is missing or empty. | Select the step in the list and press "Build it again" under the steps, so the tool builds its output in this run. From the next run on that output can be used. |
| TR-321 | A plugin of the old output needs a plugin that is no longer in your load order, or one this run has switched off while its tools work: the game, or the tool that reads it, stops on a master that is missing. | Select that step and press "Build it again" under the steps, so its output is built again for the load order you have now - or put the missing plugin's mod back in Mod Organizer. When the message says "in this run", leaving the tools after that step out of the run works too. |
| TR-322 | An old output was to be switched on at its step's place, and its line was gone from the profile's mod list by then (taken out while the run went on). | Press F5 in Mod Organizer so it lists that mod again (or put the mod back in its mods folder), then start the run again the way you started it - the step stays set to use its old output. |
| TR-323 | A profile uses one of the two LOD tools: each makes what the other makes, and keeps the other's output off. | Untick the DynDOLOD step or the AnvilLOD step in the list, then start again. |
| TR-324 | Two steps are set to write into the same mod. A step moves what its output mod holds into the run's backup before it fills it, so the later one would put the earlier one's new output away. | Open Settings > Steps and give each of the two a separate output mod (a new setup names them "<the tool's output> - <profile>"), then start again. |

**A run that stopped part way**

| code | what it means | what to do |
|---|---|---|
| TR-401 | The run ended, but a file was held by another program, so part of your profile is not back yet. | Close what holds the file (Mod Organizer, a tool left open, an Explorer preview), then press "Put my profile back". Until then that mod stays switched off, and its old output is safe in the run's backup. |
| TR-402 | Every tool finished and your outputs are on; only the last save in the game was not made. | Load the clean save yourself, walk back to where you were, and save - or run only the Final save step (right-click it). |
| TR-403 | Mod Organizer did not answer in time (a box of Mod Organizer's left open, a very large load order, a slow disk). | Open Mod Organizer once by hand and answer whatever it asks, close it, then run again from this step. |
| TR-404 | You were using Mod Organizer, and the run never closes it under you. | Finish what you were doing, close Mod Organizer, and press "Run again from" this step. |
| TR-405 | A program from an earlier start is still open (a tool, the game, a crash reporter), and Mod Organizer cannot start cleanly beside it. | Close that program (the message names it), then run again from this step. |
| TR-406 | The tool or the game did not come up. | Start it once yourself through Mod Organizer to see what it says (a missing requirement, a wrong path, an update box), fix that, then run again from this step. Settings > Tools > Test my tools checks every tool at once. |
| TR-407 | A Steam copy of the game needs Steam running first. | Start Steam, wait until it is signed in, then run again from this step. |
| TR-408 | The tool ran longer than its limit, sat without working, or closed without finishing. | Open the run's detailed log for the tool's last lines. A tool that only needs more time: raise its limit (Settings > Steps > Give up after; Synthesis building its patchers: Patcher build limit). One that asked a question nobody answered: answer it once in the tool's window (Settings > Steps > Learn settings), then run again from this step. |
| TR-409 | A guided step needs you, and the run was started where nobody can press Done (the command line, a queue left alone). | Run that step from the window, or install DevBench so the in-game steps run by themselves. |
| TR-410 | A setting the step needs is empty. | Open Settings > Steps, fill it in, and save. |
| TR-411 | The tool finished but made almost nothing, so its old output was put back. | Open the tool once by hand and look at the tool's log: it usually found nothing to work on (no worldspace ticked, a missing master, a wrong output path). A step that is right to make this little: lower "Fewest files that counts as a result" on its page in Settings > Steps. |
| TR-412 | A tool that runs hidden showed a window on your screen, so it was ended. | Run again from this step. If it happens every time, switch "Hidden" off for that step in Settings > Steps, so the tool runs in the open. |
| TR-413 | The settings kept from the tool's window are missing or damaged. | Set the tool up again: Tools (at the top of the window) > Set up again - or Settings > Steps > Learn settings -, change something in the tool's window, save, and close it. |
| TR-415 | A mod, or the game, asked a question the run cannot answer for you, so the game was closed and the step stopped. | Start the game yourself once and answer it (many such questions come only once), or switch off that mod's own setting that asks; then run again from this step. While you are at the PC you can also answer it during the run: the window names the box and waits a minute before the step stops. |
| TR-416 | Faster Archives closes the game at its start when it finds archives it can repack, and asks in a separate window. That is no crash. | Choose in its window (Repack now, or Don't offer these again) and run again from this step - or set Settings > Game steps > Faster Archives' repack offer to skip it during the run, and it asks the next time you start the game yourself. |
| TR-417 | A tool that works without a window ended with an error. | Everything it printed is kept with the run: History > Open its folder (the tool's "output.txt"), or the run's detailed log. Its last lines say what it could not do; put that right, then run again from this step. |
| TR-418 | The game took longer than the step allows to start, to load a save or to finish writing one. | Start the game yourself through Mod Organizer and load that save: a box, a crash or a very long load shows there. A game that is only slow gets more time on the step's page in Settings > Steps (the game start limit and the waits). Then run again from this step. |
| TR-419 | The game crashed more often than the step allows, or the mod that does the step's work never started. | Start the game yourself through Mod Organizer with the same mods ticked. A crash leaves a crash log beside your SKSE logs (crash-*.log) that names its cause; a grass cache needs NGIO and its grass mods set up as their Mod Pages say, a shader cache needs the shader mod ticked and loading. Then run again from this step. |
| TR-420 | There is no save for the step to load, or the game did not write the save it was asked for. | With no save yet: tick "New game" beside START (the two save steps are then left out), or make a save in the game first. A save that was not written is usually blocked by a mod: switch on Settings > Game steps > "Force the save", then run again from this step. |
| TR-421 | DynDOLOD could not be switched off in the game for the clean save, or this run has no save made with it off. | Make the clean save by hand once, as DynDOLOD's own help describes (dyndolod.info/Help/Clean-Save), untick the clean save step, and run again from the step after it. A run that begins in the middle has no clean save made in that run: start it from the clean save step. |
| TR-422 | ACMOS paints roads into the terrain LOD xLODGen makes, and found none. | Tick the xLODGen step before it (or run xLODGen once), make sure both name the same terrain LOD folder in Settings > Steps, then run again from the xLODGen step. |
| TR-423 | The step is set never to make a terrain underside, and the DynDOLOD preset it names could not be changed to say so. | Open DynDOLOD by hand, load that preset, switch the terrain underside off there and save the preset again - or switch "Never make a terrain underside" off on the step's page in Settings > Steps. |
| TR-424 | The tool's own settings file is missing, is not valid, or lacks a part the step sets. | Open the tool once through Mod Organizer, set it up and close it, so it writes its settings again; then run again from this step. A settings file the message names as broken can be moved away first. |
| TR-425 | The tool's program is inside a mod that is switched off in this profile, and Mod Organizer cannot start a program from there. | Tick that mod in Mod Organizer (the message names it), then run again from this step. |
| TR-426 | The save the step names belongs to another character than the one this setup loads. | Name a save of that character on the step's page in Settings > Steps (or leave it empty for the newest one), or pick the other character in Settings > Setup > Character to load. |
| TR-427 | A file or folder the step must read or change is held by another program, or may not be read. | Close what holds it (an editor, a sync or backup tool, a virus scan still going) or give the folder its access back, then run again from this step. |
| TR-428 | FasterNGIO is started through a small command file, and this PC's ProgramData folder has a blank in its path, which that route cannot take. | Make the grass cache with the game itself instead: Settings > Steps > Grass cache > How: game, and Settings > Game steps > "Allow writing into the game folder". |
| TR-429 | DevBench, the mod the in-game steps work through, answered one of the step's calls with an error. | Update DevBench and make sure it is ticked in this profile, then run again from this step. If it fails the same way, send a bug report with this run (History > Help me report a bug). |
| TR-430 | This step's tool has no window to set it up in. | Its options are on the step's page in Settings > Steps, and its command-line options on Settings > Command line. |
| TR-431 | Windows did not hand over its list of running programs, so the step could not tell whether the game is open. | Run again from this step in a moment. If it keeps happening, a security program is in the way: allow Tool Runner in it. |
| TR-432 | Windows would not let this program hold a program the run started - as it does when that program runs as administrator and this one does not. | Start both the same way (both normally, or both as administrator), then run again from this step. |
| TR-433 | The tool's window did not show what this step looks for and presses. | Settings > Tools > Test my tools opens each tool and says what it finds. The usual causes: a version of the tool newer or older than the step knows, a box the tool shows at its start, or (DynDOLOD) its Expert mode switched off. Close such a box or set the tool up once by hand, then run again from this step; a tool that works by hand and still fails in a run is worth a bug report (History > Help me report a bug). |
| TR-434 | The tool closed or finished without the file it is there to make. | Run the tool once by hand through Mod Organizer and watch it to its end: its window or its log says why it made nothing (a setting of the tool's, a requirement that is missing, an output folder it may not write into). Then run again from this step. |
| TR-435 | The tool itself reported a problem, or asked something the step cannot answer for you. | The message holds the tool's words. Run the tool once by hand through Mod Organizer to see it in full, and look it up on the tool's Mod Page (right-click the step). A question it asks every time: answer it once in the tool's window (Tools, at the top of the window), then run again from this step. |

**Putting back and undoing**

| code | what it means | what to do |
|---|---|---|
| TR-501 | A run or a put-back is still at work. | Wait until it has ended, then press the button again. |
| TR-502 | The undo could not finish (a file held by another program, Mod Organizer moved). | Close what holds the file and undo the run again from History. What already moved is on record, and nothing is lost: its files are in the run's backup. |
| TR-503 | Only the last run that changed a profile can be undone, and only once. | To go further back, bring an older output back by hand from that run's backup folder (History > Open its folder names it). |
| TR-504 | The files an undo needs were removed (old backups are tidied after each run, or the folder was cleared by hand). | This run can no longer be undone. Raise "Backups to keep" in Settings > Backups to keep more of them in future. |

## The window's language

The window comes in English, Deutsch, Español, Français, Italiano, Polski, Português (Brasil), Türkçe, Русский, Українська, 日本語, 简体中文 and 한국어. Pick one in **Settings > Program > LANGUAGE**; it applies at the next start. What the program writes while it works (the log, the messages, the run's summary) stays English, so a bug report reads the same for everyone.

An added language file adds a language or corrects a shipped one, text by text: one file, `Languages\\<its name>.json` in the data folder, each English text and its translation. **Make a language file** writes every text of the window into such a file, each waiting for its translation; a file you already started keeps what it holds. A file named like a shipped language (for example `Deutsch.json`) is laid over it: what it translates wins, what it leaves out keeps the shipped words.

## Add-ons: for modders

You can add your patcher with one file in the patcher's mod, with no code of yours loaded into the program. Put a `.json` file in a folder called `Tool Runner` in that mod's folder:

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
- `minutes` (optional, 60 if left out; 1 to 600): how long it may take. The player can change it on the step's page in Settings.
- `page` (optional): an https:// link to your tool's page, shown to the player with your add-on.
- A key the file does not have in this list is named as a typing mistake, and comments and trailing commas are allowed.
- `before` / `after` (optional): the step it goes before or after, by its key (see The steps). If you name neither, it goes before TexGen, so the LOD tools see what it made.

The player sees what your file will start and allows it once in Settings > ADD-ONS, and is asked again if your file changes. **Check my add-on file** there, or `"Tool Runner.exe" addon-check <file>`, says in plain words what is wrong with it.

## Credits and license

The tools it runs belong to their authors; Tool Runner only starts the copy you downloaded and presses its buttons, and none of their files are in the download:

- DynDOLOD, TexGen and xLODGen - sheson
- PGPatcher - hakasapl and its contributors
- Landscape Fixer and TreeLODGen - Cl3mus
- ACMOS Road Generator - DoubleYou
- Faster NGIO Grass Cache - hanotak
- AnvilLOD - Julio005
- Synthesis - Noggog and the Mutagen team
- Pandora Behaviour Engine Plus - the Pandora team
- DevBench - alandtse
- Mod Organizer 2 - the Mod Organizer 2 team

Landscape Fixer's source (Cl3mus, GPL-3.0) was read to follow it the way it works; nothing of its code is in the program. The window's accent brushes are generated from WPF's own theme files (MIT license, the .NET Foundation).

Ideas from other tools, each written fresh - no code of theirs is in it:

- PGPatcher (hakasapl, GPL-3.0) - an output holding only meta.ini counts as empty; the old output is touched only once everything else is ready.
- Cl3mus's tools (GPL-3.0) - the run order, and one dedicated output per tool.
- Synthesis (the Mutagen team, GPL-3.0) - its programs end with it, as Stop now ends every program a run started.
- DynDOLOD (sheson, its public help pages) - no generated output active while generating, and the clean-save rules.

Built on Microsoft .NET (MIT). Tool Runner is GPL-3.0-or-later.
