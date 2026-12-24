# Getting Started

## Install with the launcher

You need your own Xbox 360 copy of **Midnight Club: Los Angeles Complete Edition** (the USA and Europe disc). If you already have a disc image (`.iso`) or a folder with all the extracted files, you're ready. If you have the disc, see [Dumping Your Game](Dumping-Your-Game).

### Download and open the launcher

Open the [LARecomp releases](https://github.com/mzzvxm/LARecomp/releases) and find **Assets** under the latest stable release. Download just the launcher for your system. It is unsigned. Only continue past a warning if you trust the download.

| System | Download | How to open it |
|---|---|---|
| Windows (x86-64, Direct3D 12 or Vulkan) | `LARecompLauncher.exe` | Double-click it. If SmartScreen warns you, choose **More info** then **Run anyway** if available. For Smart App Control, see [Troubleshooting](Troubleshooting#installing-the-launcher-and-game). |
| Linux (x86-64, Vulkan) and Steam Deck | The file starting with `LARecomp-Launcher-` and ending in `-x86_64.AppImage` | Right-click it, open **Properties > Permissions** and allow it to run as a program. In Dolphin, tick **Is executable**. Open the file. |
| Mac (Apple silicon, macOS 26 or later) | `LARecomp-Launcher-macOS-arm64.zip` | Double-click the ZIP, then open **LARecomp Launcher**. If macOS cannot verify the developer, open **System Settings > Privacy & Security**, scroll down to **Open Anyway** and confirm. |

### Set up the game

1. Select **Start**.
2. On **Game**, select **Choose the disc image** and open your `.iso`. You can leave it as one file. For an extracted copy, select **Choose a folder** and pick the folder that contains `default.xex`. Wait for the check to finish, then select **Next**.
3. On **Folder**, choose where to install LARecomp. Use the suggested folder or **Browse** for an empty folder on a local drive. Check the space shown here. Allow about 6 GB, plus room for the game files if copied. Setup extracts the game from an ISO and leaves the ISO in place. Select **Next**.
4. On **Channel**, choose **Stable** for the released version. Select **Next**.
5. Check the summary and select **Install**. Stay connected to the internet. The launcher downloads what it needs, builds the game on your computer and prepares the graphics. This can take a while.
6. On Mac, if **APPLE'S COMMAND LINE TOOLS** appears, select **Install** and follow Apple's prompts. Allow a few extra GB. Leave the launcher open while it waits. If the installer never opens, select **Install again**.
7. When setup finishes, select **Play**. If any graphics preparation was left unfinished, you may see a progress window or notice brief stutters. On **SELECT PROFILE**, choose **+ NEW PROFILE**, enter a name and select **PLAY**. Leave **Always use this save** ticked to skip this screen next time. If the game finds a Xenia or RPCS3 save, you can import it or choose **Skip - start without a save**.
8. Next time, open the launcher and select **Play** on **Home**.

If setup stops, see [Troubleshooting](Troubleshooting#installing-the-launcher-and-game).

### Start from Steam

From LARecomp 1.0.1 on, Steam can start the game through the launcher without showing the launcher's window.

1. Set up the game in the launcher first and check that **Play** works.
2. In Steam, choose **Games > Add a Non-Steam Game to My Library** and pick the launcher file.
3. Open the new entry's **Properties** and set **Launch Options** to `--play`.

On Windows, the launcher's window can't open through Steam. From LARecomp 1.0.2 on, Steam starts the game right away there, even without `--play`.

If the game cannot start, a message says why. To update the game or change launcher settings, open the launcher itself. People are playing on the Steam Deck, but we do not have one to test with. If something breaks there, please [report it](Troubleshooting#report-a-problem).

## Requirements

For contributors building from source, see the [README](https://github.com/mzzvxm/LARecomp#building-from-source-for-contributors). The launcher handles the build for you.

| Item | Requirement |
|---|---|
| SDK | ReXGlue SDK 0.15.0 (LAR-RXSDK, branch LARecomp). A prebuilt SDK needs nothing more; building the SDK from source needs a Vulkan SDK 1.4.313 or newer. |
| Build tools | CMake 3.25 or newer, Clang 23.1.7 (Windows and Linux) or Apple Clang 17 or newer with the macOS 26 SDK or newer (Mac), Ninja. MSVC does not build the project. |
| Release builds | Release and RelWithDebInfo builds use ThinLTO (`LARECOMP_LTO`, on by default with Clang; off with `LARECOMP_ASAN`). The final link takes longer and needs more memory than a build without it. The number of link jobs is sized from the free memory when CMake configures; set `LARECOMP_LTO_JOBS` to choose it, and close other programs before a build if the configure step warns that it will use one job. On Linux it needs `ld.lld` of the same version as Clang; with clang-cl it needs `lld-link`. `-DLARECOMP_LTO=OFF` builds without it. Source: `cmake/ThinLto.cmake`. |
| Game data | Your own copy of the game. The repository ships none. |
| Platform | Windows and Linux on x86-64, macOS 26 or later on Apple silicon. `LARECOMP_GPU` (the Plume renderer) defaults to ON (`CMakeLists.txt`). |
| Linux and the Steam Deck | A Vulkan driver. A driver without `VK_KHR_sampler_mirror_clamp_to_edge` (Vulkan 1.2's `samplerMirrorClampToEdge`) still runs: the game's mirror-clamp texture modes are made as mirrored repeat and the log says so (`[gpu] sampler: this device cannot make mirror-once addressing ...`). A game installed with the LARecomp launcher is built with the launcher's build kit, which brings its own C++ library (libc++), so it needs no particular libstdc++. A build made with the system's compiler (by hand, or by the launcher where its kit cannot start) links the system's libstdc++, which must be version 13 or newer (SteamOS 3.5+, Ubuntu 24.04+, Fedora 39+, Arch kept up to date; the README's "Linux and the Steam Deck" lists them): an older system refuses to start and the terminal shows a `GLIBCXX_3.4.31 not found` line. The game needs no GTK: where it asks for a file (the ISO of the first-run setup, a save to import) it opens the system's file chooser (the desktop portal, or zenity) and, on a system that has neither, shows a box to type the path in. Online play works on Linux as on Windows and the Mac, and players on all three play together. |

## Game data folder

To get the files from your disc, see [Dumping Your Game](Dumping-Your-Game).

The game itself looks for a folder holding `default.xex` and at least one of `xarchive_cache.rpf`, `xarchive_audio.rpf`, `xarchive_audlo.rpf` (`src/larecomp_app.cpp`). The startup check then requires all three archives (`src/isoinstaller/larecomp_iso_installer.cpp`).

Lookup order at startup:

1. `--game_data_root` on the command line, if it is valid.
2. The `MCLA_GAME_DATA` environment variable, if it is valid.
3. The folder remembered from a previous ISO install.
4. Walking up from the executable folder. At each level it checks `MCLA_Game_Files/`, `game/`, `assets/`, then the level itself.

An invalid `--game_data_root` or `MCLA_GAME_DATA` value is reported and ignored; auto-detection continues. If nothing is found, the install wizard runs (see below). The fallback location is `assets/` beside the executable.

## First launch

Several dialogs can appear before the game starts. Each is skipped when it has nothing to offer.

| Dialog | When it appears | How to skip or script it | Source |
|---|---|---|---|
| ISO install wizard | No valid game data folder was found. Validates that the ISO is an Xbox 360 image whose `default.xex` carries the expected title, then installs into the game data folder. | `LARECOMP_INSTALL_ISO` environment variable runs an unattended install. | `src/isoinstaller/larecomp_iso_installer.cpp` |
| Save import wizard | There is no usable `mc4.sav` in the content store and the game finds a save to import. Imports a save from Xenia (`mc4.sav`, copied as is) or RPCS3 (`RAGE.SAV`, build tag patched). | `skip_save_import` cvar. Skipping is not an error; the game creates a new save. | `src/saveporter/larecomp_save_porter.cpp` |
| Save picker | Asks for a name on first start. **Always use this save** is ticked on that first prompt. Choose an existing save, start a new one or tick Always use this save. The footer shows the licence, LARecomp credits and build identity. | Always use this save sets `profile_auto_select` with `user_name`. Hold Shift at startup to open the picker for one run. | `src/profile/larecomp_profile_picker.cpp` |

The ISO install wizard and the other dialogs are ImGui windows drawn before the runtime exists.

## Where things are written

| Path | Contents | Source |
|---|---|---|
| `larecomp.toml` | Saved settings. Flat `key = value` lines. | `src/mc_engine/core/config_save.cpp`, README |
| `logs/larecomp_NNN.log` | Rolling main log. | `src/spdlog_console.cpp` |
| `cache/shaders/` (`shader_pack_dir`) | The shader packs, built from your game files on the first start. Its `city` folder holds the ray tracing data (see [Ray tracing data](#ray-tracing-data)). Where that folder cannot be written the packs go to `larecomp/cache/shaders` in the local application data folder. | `src/gpu/shaders.cpp` |
| `logs/city_pack_build.txt`, `logs/city_hit_build.txt`, `logs/city_hit_check.txt` | The logs of the city data actions. | `src/bootprogress/city_pack_rules.h` |
| `logs/join_server.txt`, `logs/online_tables.json` | The result of `--join_server` and the tables the launcher reads. See [Online Play](Online-Play). | `src/mc_engine/online/server_browser/join_server_core.h`, `src/mc_engine/online/online_tables_core.h` |
| User data root | Saves, shader cache, achievements. Defaults to a `larecomp` folder under the user's Documents. If that cannot be written, data moves to a `larecomp` folder under the local application data folder, existing saves are copied, and a `.moved_from_documents` marker keeps it there. Setting `user_data_root` (`app.user_root`) overrides the choice. | `src/larecomp_app.cpp` |
| `mc4_owned_cars.bin` | Cars beyond the first 30, kept beside the save when `owned_cars_limit` is above 30. Copy the whole save folder to keep the extra cars and their matching files. | `src/mc_engine/hooks/owned_cars.cpp` |
| `<mod folder>/` | `modloader/`, `mods/` or `models/` beside the executable. See [Mod Loader](Mod-Loader). | `src/mc_engine/modloader/modloader.h` |
| `debug_options.txt`, `menu_cameras.txt` | Read from the working directory. See [Debug Options](Debug-Options) and [Menu Cameras](Menu-Cameras). | `src/mc_engine/hooks/dev_options.cpp`, `src/mc_engine/camera/menu_camera.cpp` |

The garage holds up to 255 cars. The original game stops at 30; set `owned_cars_limit=30` in `larecomp.toml` and restart to go back to that. If you saved with the limit at 30 after owning more cars, restore the higher limit and set `owned_cars_recover_unmatched=true` for one start to recover the extra cars.

## Ray tracing data

SUN SHADOWS RT, CITY IN CAR PAINT RT, BOUNCE LIGHT RT, ray traced ambient occlusion and SURFACE REFLECTIONS RT use [city data](Settings-Renderer-Advanced#ray-traced-city-shadows-reflections-bounce-light). The game or launcher makes it from your game files under `cache/shaders/city`. It takes about 500 MB.

- The launcher's setup builds it after the shader packs and graphics pipelines. It needs about 260 MB of free space for the first file and 300 MB for the other two. If setup only finishes the first file, SUN SHADOWS RT can still use it and setup retries the rest on the next update.
- Without the launcher the game builds the same files itself, in the background, the first time an effect that reads them is on; the rows that wait say BUILDING DATA until they are done.
- By hand: `larecomp.exe --build_city_pack`, then `--build_city_hit`; `--check_city_hit` says whether they are current (and `--check_city_hit_deep=true` reads them all back). See [Launch actions that do a job and close](Settings-Reference#launch-actions-that-do-a-job-and-close).
- Delete the `city` folder and it is built again. It is also built again by itself when the game files or the program's version change.

## Launcher interface

For launcher or setup tooling, the game can export `settings-ui.json` with `--dump_settings_ui` and probe the current machine with `--probe_machine[=<file>]`. The build publishes `install-manifest.json` for setup actions and paths, and `--describe` reports the game's contract identity. The schemas and examples are in `contract/`.

The machine report includes per-API ray tracing and Ray Regeneration facts for D3D12 and Vulkan, along with the NVIDIA adapter-name check for DLSS Frame Generation. The install manifest supplies individual game-root and debug-menu launch arguments and the supported `default.xex` size. The settings UI file reports both the first-start preset and the preset used for an older file with covered settings.

## Settings: how they are set

Most settings are cvars. A cvar can be set three ways:

- In the pause menu: Options, then the Settings tab. Rows are listed in [Settings Reference](Settings-Reference). On the PAUSE tab, QUIT GAME follows SAVE GAME and opens the same Yes/No confirmation as QUIT on the SETTINGS tab.
- On the command line as `--name=value`.
- In `larecomp.toml` beside the executable.

On first start, the native renderer uses the recommended graphics preset for your GPU. A saved preset takes precedence. Preview 2 files with saved effect settings and no preset start on CUSTOM. The game renders at native resolution by default. Choose upscaling and render scale separately on GRAPHICS > DISPLAY. [Graphics presets](Settings-Reference#graphics-presets)

Every user-facing cvar is listed in [Settings Reference](Settings-Reference), with the menu row when one exists.

Names: since 0.11 the SDK's own settings have scoped names (`gpu.vsync`, `ui.fullscreen`, `app.user_root`) and LARecomp's own are `larecomp.<name>`. The names players know still work in the file, on the command line and in the environment (`vsync`, `mcla_gpu_ao`, `--mcla_gpu_ao=...`, `REX_MCLA_GPU_AO`); [Settings Reference](Settings-Reference#sdk-cvars-referenced-by-this-repository) lists the new names.

### When the game rewrites `larecomp.toml`

Settings changed in the pause menu apply at once and are saved when the submenu is left (`src/mc_engine/menus/pause_menu.cpp`); closing the game with Alt+F4 or the window's close button while a page is still open saves its change too. Rules from `src/mc_engine/core/config_save.cpp` and `src/profile/larecomp_profile_store.h`:

- Only cvars changed at runtime (by a menu, the F4 settings panel or the console) are written. Values that came from the command line, the environment or the file itself are not.
- Debug-only changes made in the DEBUG menu, F4 panel or console normally last one session. The F4 panel's Ctrl+S reports how many it skipped. To keep a debug setting, use a launch argument or write it in `larecomp.toml`. The game saves `mcla_gpu_preset_from` when it records the starting preset for CUSTOM.
- Only the affected lines are rewritten. Other lines, comments and keys the build does not know stay as they are.
- A changed value that returned to its default only rewrites a line the file already has.
- The vendor denoiser toggle saves an explicit ON or OFF. For older files, `mcla_gpu_denoiser=rr` means ON, `ours` means OFF, and `auto` follows the current default. A saved `mcla_gpu_vendor_denoiser` takes precedence.
- Keys are looked up above the first `[table]`; new keys are added there.
- The file is written to a temporary file and moved over the original, so a crash mid-write does not leave half a config.
- A value that cannot be written as valid TOML is skipped with a warning in the log.

Restart-only rows are different: the row's label carries `(RESTART)` or `(NEXT START)`, the new value is written to the file when the submenu is left, and the live value does not change until the next launch. Leaving a menu with such a change offers RESTART NOW or later. The menu writes them as they are listed in the log: `N restart-only setting(s) written to <file>; they apply on the next launch`. On Windows and Linux, the restarted game waits for the previous session to finish before loading your settings and save. The renderer and the graphics API are not menu rows any more (see [Settings Reference](Settings-Reference#pause-menu-layout)).

### Environment variables

The variables the build reads, with their defaults and effects, are in [Settings Reference](Settings-Reference#environment-variables).

### Log level

The log level is `info` in every build. To change it, set the environment variable `REX_LOG_LEVEL`. `trace` writes enough to disk to cause stutter.

## Overlay and hotkeys

| Key (cvar) | Action | Source |
|---|---|---|
| F4 (`bind_mcla_settings`) | Toggle the settings panel. The key is the setting `ui.bind.mcla_settings` (the flat name `bind_mcla_settings` works too), F4 by default. The SDK's own settings overlay is unbound so that it does not take F4. | `src/larecomp_app.cpp`, `src/mc_engine/ui/settings.cpp` |
| F3 (`bind_mcla_telemetry`) | Toggle the telemetry overlay. Its PERFORMANCE card shows the rendered frame rate and frame time over the last second, the 1% low and 99th percentile frame time over the last five, and a graph of the time between presents. With frame generation it shows the rendered and the shown rate side by side. Below them are the GPU's time for a frame, the game's busy processor threads, its memory, video memory against its budget, and the frame pacing's latency and step when pacing is on. Nothing is measured while the card is closed. The key is the setting `ui.bind.mcla_telemetry` (the flat name `bind_mcla_telemetry` works too), F3 by default. The SDK's own debug overlay is unbound so that it does not take F3. | `src/larecomp_app.cpp`, `src/mc_engine/ui/debug_overlay.cpp` |
| F6 (`ui.bind.friends`) | **LARECOMP ONLINE** opens on the last tab used. Choose **Servers**, **Friends**, **My profile** or [Mods](Mod-Browser). On Mac, try **Fn** or **Globe** with **F6**. With a controller, see [Online Play](Online-Play#open-the-online-window). | `src/larecomp_app.cpp`, `src/mc_engine/ui/hub.h` |
| F9 (`bind_map_warp`) | Warp to a mod's warp point and back. See [Map Mods](Map-Mods). | `src/mc_engine/gameplay/map_warp.cpp` |
| F1 (`bind_mcla_compare`) | Compare key (Plume renderer), a developer tool: only in builds made with the CMake option `LARECOMP_DEV_TOOLS=ON` (off by default, so not in a release). Flips the effect selected with F12 the other way than your setting has it, with a label at the top of the screen; press again to go back. Nothing is saved. See [Debug Options](Debug-Options#compare-keys-in-developer-builds). | `src/mc_engine/display/effect_compare.cpp` |
| F2 (`bind_gpu_texture_dump`) | Dump the textures of the next frame (Plume renderer). See [Texture Modding](Texture-Modding). | `src/gpu/renderer.cpp` |
| F10 (`bind_gpu_trace_next`) | Write a raw trace of the next guest frame (Plume renderer). | `src/gpu/renderer.cpp` |
| F11 (`bind_gpu_renderdoc_capture`) | Capture the next frame with RenderDoc (Plume renderer). | `src/gpu/renderer.cpp` |
| F12 (`bind_mcla_compare_next`) | Developer builds only (`LARECOMP_DEV_TOOLS=ON`): selects the next effect for the compare key (bounce light, sun shafts, ambient occlusion, shadow filter, self-reflections, then the first again), with a label at the top of the screen. | `src/mc_engine/display/effect_compare.cpp` |
| Ctrl+F12 (`ui.bind.mcla_director`) | Open or close the Director panel, the trailer toolkit's window (the setting `mcla_director_panel`, also a row on the DEBUG menu's TOOLS page). See [Settings Reference](Settings-Reference#debug-and-diagnostics). | `src/mc_engine/ui/director_panel.cpp` |

Start or Escape opens the pause menu. [Settings Reference](Settings-Reference#pause-menu-layout) has its layout.

## Related

- [Dumping Your Game](Dumping-Your-Game)
- [Troubleshooting](Troubleshooting)
