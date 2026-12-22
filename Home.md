# LARecomp Wiki

LARecomp is a static recompilation of Midnight Club: Los Angeles (Complete Edition) for Windows and Linux (x86-64) and the Mac (Apple silicon), built on the [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk). It runs the game's own code natively, with a renderer of its own (Plume), an in-game settings menu, a mod loader, online play through community servers, and many fixes for modern hardware.

> [!IMPORTANT]
> You need your own copy of the game. LARecomp ships no game data. See [Dumping Your Game](Dumping-Your-Game) to get it from your disc, and [Getting Started](Getting-Started) to install it with the launcher.

The [README](https://github.com/mzzvxm/LARecomp#readme) has the project overview and build instructions. LARecomp is licensed under GPL-3.0-only with additional terms. The save picker shows the licence and team credits. [Licence and additional terms](https://github.com/mzzvxm/LARecomp#license)

## Where to start

- **First time here:** [Getting Started](Getting-Started), then [Troubleshooting](Troubleshooting) if something does not look right.
- **Want to change a setting:** [Settings Reference](Settings-Reference) lists the menu pages and settings.
- **Want to play online:** [Online Play](Online-Play).
- **Want to install or make a mod:** [Mod Browser](Mod-Browser) to install one, [Mod Loader](Mod-Loader) to make one.
- **Want to host a server:** [Relay Server](Relay-Server).
- **Met a word you do not know:** [Glossary](Glossary).

## Wiki pages

### Basics

| Page | Contents |
|---|---|
| [Dumping Your Game](Dumping-Your-Game) | Get the game files from your own disc: what is accepted, the ways to dump, how to check them. |
| [Getting Started](Getting-Started) | Launcher setup, requirements, game data folder, first launch, where settings and logs live, the ray tracing data, when `larecomp.toml` is rewritten, hotkeys. |
| [Troubleshooting](Troubleshooting) | Known issues, log messages and their fixes, Linux and the Steam Deck, FAQ. |
| [Glossary](Glossary) | Project terms. |

### Settings

| Page | Contents |
|---|---|
| [Settings Reference](Settings-Reference) | Every setting with type, default, range, menu location and source file; the pause menu layout; the DEBUG menu; environment variables. |
| [Settings Renderer Advanced](Settings-Renderer-Advanced) | How the lights, reflections and ray traced effects of the Plume renderer work, and the diagnostic and tuning settings of the two renderers. |
| [Debug Options](Debug-Options) | `debug_options.txt` and the table of the game's developer options. |

### Game features

| Page | Contents |
|---|---|
| [Photo Mode](Photo-Mode) | Photo mode and the photo album: fixes, EXPORT ALBUM and options. |
| [Director Mode](Director-Mode) | Set up a shot with camera keys and car routes, then record a take. |
| [Custom Music](Custom-Music) | Put your own MP3 files on the radio: format, manifest, limits. |
| [Menu Cameras](Menu-Cameras) | Place the camera of the menus with `menu_cameras.txt`. |

### Mods

| Page | Contents |
|---|---|
| [Mod Browser](Mod-Browser) | Install, update and switch mods on or off from inside the game; `mod.toml`. |
| [Mod Loader](Mod-Loader) | Mod folder rules, load order, reload behavior, characters, raw files, a worked example, failures. |

### Content modding

| Page | Contents |
|---|---|
| [Car Mods](Car-Mods) | Replace or add cars, hide the donor's car, add parts to a shipped car, garage lists. |
| [Car Rigs](Car-Rigs) | Moving parts and light effects on a mod's car, and leaving out some of the game's effects, with data files only. |
| [Wheel Mods](Wheel-Mods) | Replace or add wheels; how a car finds its wheels. |
| [Texture Modding](Texture-Modding) | Replace and dump textures; hash naming; formats. |
| [Map Mods](Map-Mods) | `warps.txt`, `glows.bin`, `lights.bin`, `breakables.bin`. |
| [Scenery Mods](Scenery-Mods) | Replacing the garage scenery: the `.xdr` format and how to build one. |
| [Vinyls](Vinyls) | Export and import vinyls (`.vgp`). |
| [String Replacement](String-Replacement) | Dump and replace game text. |

### Development

| Page | Contents |
|---|---|
| [Working on the Code](Working-on-the-Code) | Mid-asm hooks, regenerating the code, source layout. |

### Online

| Page | Contents |
|---|---|
| [Online Play](Online-Play) | F6 window, friends, player cards, rooms, server browser, nick check, Rate My Ride and leaderboards. |
| [Online Tournament](Online-Tournament) | The weekly tournament: how it runs, prizes, and the server's `tournament.txt`. |

### Server hosting

| Page | Contents |
|---|---|
| [Relay Server](Relay-Server) | Host an online relay: build, run, `server.toml`, mod hosting, nick check, limits, dashboard. |
| [Master Server](Master-Server) | Host the server list and nick registry, manage listings in the admin panel. |
| [Rate My Ride Server](Rate-My-Ride-Server) | Host the shared Rate My Ride and leaderboards server and set daily limits. |

## Status

The pages describe the `main` branch as of 27 November 2026. The project changes quickly: when a page and the game disagree, the game's log is the truth, and the page is out of date.

## Conventions

- Paths in backticks are relative to the repository, or to the executable folder when they describe runtime files.
- `<mod folder>` means whichever of `modloader/`, `mods/` or `models/` exists beside the executable.
- "Source" columns name the file where the claim was checked.
- A setting is a cvar: it can be set in the pause menu (when a row exists), on the command line as `--name=value`, or in `larecomp.toml`.
