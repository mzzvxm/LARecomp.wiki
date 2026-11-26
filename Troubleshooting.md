# Troubleshooting

Built from log and error strings in the source and from the README's known issues. If a symptom is not here, the repository does not describe it. When a setting seems to do nothing, check where its value comes from: a command-line option beats an environment variable, which beats `larecomp.toml` (see [Getting Started](Getting-Started#when-the-game-rewrites-larecomptoml)).

## Known issues (README)

| Issue | Detail |
|---|---|
| Dithered alpha on shadows and foliage | A dither pattern on shadow edges and vegetation. The README says the cause is not pinned down: either the GPU plugin's handling of the dither pattern, or the game's shaders dithering at a pattern scale that assumes 1280x720 output. It is the only rendering issue the README lists as left. In the LARecomp renderer two causes are fixed: the soft and PCSS shadow filters no longer add a per-pixel grain (the noise turn runs only while a temporal upscaler runs), and in daylight your car's shadow comes from the car shadow map alone (GRAPHICS > LIGHTING AND SHADOWS > CAR SHADOWS), with no second, dotted edge of the game's own. A stipple on some world shadow edges (buildings, poles) is still being looked into: it is the same with every SHADOW FILTER value, so it does not come from the filter. |
| Intro movies play fast | Pacing follows the frame rate unlock; a frame cap does not help. Press A to skip, or turn on `skip_intro`. `intro_original_speed` (menu: RECOMP SETTINGS > ORIGINAL INTRO SPEED, default `true`) presents the start-up legal screens and logos at 30 per second. |
| Frame rate collapses below 10 FPS after a long session | The README traces it to an unsigned underflow in the SDK's vblank timer. Workaround: start with `--clock_no_scaling=true`. Whether the flag costs frame rate is stated as not settled. |

## Startup and game data

| Symptom or message | Cause and fix |
|---|---|
| Install wizard appears although you installed | No valid game data folder was found. A folder counts only with `default.xex` and at least one of `xarchive_cache.rpf`, `xarchive_audio.rpf`, `xarchive_audlo.rpf`. See [Getting Started](Getting-Started#game-data-folder). |
| `game_data_root is set to '...' but that directory has no default.xex plus xarchive_*.rpf; ignoring it and auto-detecting instead` | The folder passed with `--game_data_root` is not valid. Logged at startup under `Game data:`. |
| `MCLA_GAME_DATA is set to '...' but that directory has no default.xex plus xarchive_*.rpf - ignoring it and auto-detecting instead.` | Same for the environment variable. Printed to stderr, because logging is not up yet. |
| `no game data found from the executable directory (...); falling back to '...'` | Auto-detect found nothing; the wizard runs against that fallback. |
| `Game files are missing and there is no UI to install them from` | The install wizard cannot be shown. |
| `Embedded achievements.toml resource is empty` / `not found` | The achievements metadata resource is missing from the build. |
| Message box: `LARecomp cannot save to ... Your saves are kept in ... instead` | The default user folder is not writable. The code mentions Controlled Folder Access as a cause. Saves, cache and the rest moved to a `larecomp` folder under the local application data folder and existing saves were copied. |
| `cannot write to '...' nor to '...'; saves and the shader cache will fail` | Neither location is writable. Set `user_data_root` to a writable folder. |
| Message box: `LARecomp could not start on this PC's graphics card.` with a line such as `Direct3D 12: the device could not be made, and this is Windows 10 version 2004 (build 19041.746), which has not had the update (KB4601319, build 19041.804 or newer) that Windows 10 needs to run the Direct3D 12 files that come with the game; Windows Update installs it` | The game ships its own Direct3D 12 runtime, and Windows 10 accepts it only from version 1909 with a servicing update: KB4601315 for 1909 (build 18363.1377 or newer), KB4601319 for 2004 and 20H2 (19041.804 and 19042.804 or newer). Install the update the line names (Windows Update does), then start again. A line that says `which is older than the Windows 10 version 1909 ...` means the Windows 10 itself is too old: update it to a newer version. Windows 10 21H1 and newer, and Windows 11, are not affected. Where the Windows is not the cause the line says `no graphics card here has a driver for it` or `the graphics driver could not be started (is it installed and up to date?)` instead: update the graphics driver. The log has the same sentence as `[gpu] Direct3D 12 could not be started, and ...`. |
| The same box, and the graphics card is too old for it | The native renderer asks for Direct3D 12 shader model 6.0 and binding tier 2. The program keeps a second renderer, the compatibility renderer, which also runs on cards with shader model 5.1 or binding tier 1, with fewer options (no ambient occlusion, HDR, upscalers or frame generation) and a lower frame rate. The box has a button, **Use the compatibility renderer** (the first button and the default; **Close** is next to it): it saves the choice and starts the game again. The shader build's failure dialog has the same button (**COMPATIBILITY RENDERER**), and after two starts in a row that never got going the next start offers it. By hand: put `gpu.driver = "d3d12"` (`"vulkan"` on Linux) in `larecomp.toml`, or start with `--gpu.driver=d3d12`; `gpu.driver = "larecomp"` is the native renderer again. If a launch option or `REX_GPU_DRIVER` already sets `gpu.driver`, the box names it instead of offering the button. |

## ISO install wizard

Error texts shown by the wizard (`src/isoinstaller/larecomp_iso_installer.cpp`):

| Text | Meaning |
|---|---|
| `Unable to open the selected ISO.` | File cannot be opened. |
| `The selected file is not a recognized Xbox 360 game ISO.` | Not an Xbox 360 disc image. |
| `The ISO root directory could not be read.` / `is invalid.` | Damaged image. |
| `The ISO does not contain default.xex.` | Wrong image. |
| `The selected ISO is not MCLA: CE. Found Title ID: <id>` | Wrong game. |
| `Title ID could not be found in the ISO's default.xex.` / `default.xex is not a valid Xbox 360 executable (Missing XEX2 magic).` / `Failed to read default.xex header.` | The executable in the image could not be validated. |
| `Unable to create the game directory: ...` / `Unable to create an install subdirectory: ...` / `Unable to create <path>.` / `Failed to write <path>.` | Target is not writable or has no space. |
| `Failed to read <path> from the ISO.` | Read error in the image. |
| `The ISO contains an unsafe file path.` | The image holds a path outside the install folder; the install refuses it. |
| `The ISO directory tree is unexpectedly large.` / `Failed to read an ISO directory entry.` / `...name.` / `The ISO contains an invalid directory entry name.` | Image structure problems. |
| `Installation completed, but game files are missing from the install directory (see the log for which).` | Check the log. |

## Settings and saving

| Symptom or message | Cause and fix |
|---|---|
| `Config: could not write <path>; the file is as it was` | The settings file could not be replaced. It is written to a temporary file and moved over, so the old file is intact. |
| `Config: <name> not saved, its value cannot be written as TOML` | The value is not valid TOML (for example a string that is not UTF-8). The setting is not saved. |
| `Config: no path to save to` | No config path known. |
| A change in the menu did nothing | Restart-only rows (native MSAA and anisotropy, FSR1 preset and the like) are held until the next launch. The label carries a `(RESTART)` or `(NEXT START)` suffix, and leaving the menu offers RESTART NOW. A debug-only setting changed in the DEBUG menu or the F4 panel lasts one session and is not written to `larecomp.toml`. A command-line option or an environment variable beats the file, so look there when a value in `larecomp.toml` has no effect. |
| `[pause-menu] could not write the restart-only settings to <path>` | The toml could not be written. |
| A command-line value is not kept | By design: values from the command line or environment are never written back (see [Getting Started](Getting-Started#when-the-game-rewrites-larecomptoml)). |
| Rows of the other renderer are missing | The menu lists only the rows of the renderer running at launch. |
| Crash when clicking a pause-menu row | Update to a build with the menu mouse fix. Older builds could crash when a visible row had no usable menu entry. |

## Performance

- Stutter in a non-Release build with logging on: set `REX_LOG_LEVEL=warn`. The README says `trace` logs about 7,500 lines (1.4 MB) per second during gameplay.
- Frame pacing: use `fps_limit` (30, 60, 120, 144, uncapped). `real_frame_delta` is not a cap; it feeds the simulation the measured frame time. Turning it off returns to the 30 Hz timestep; the cap, hitch clamp and city LOD keep working.
- `MCLA_TIMING_LOG=1` writes a frame timing log. From `documentation/RUNNING.md`: `vblank` in the millions in the interrupt split is the SDK vblank underflow (use `--clock_no_scaling=true`); `cpu` climbing with `poison` above 0 is a corrupt command buffer by the game's own check; everything flat while fps falls points at guest CPU.
- HUD or minimap glitches: the README suggests `MCLA_ALLOW_INVALID_FETCH=false`.
- Crashes: the crash handler writes the resolved call stack into the main log, not a separate file.
- Reporting a graphics problem (a start that fails, a crash, wrong graphics): send `logs/larecomp_NNN.log` with its `[gpu]` lines. They name the card and driver, the video memory budget, the Windows version and, in one line, what the card and driver can do: `[gpu] capabilities: ...` (Direct3D 12: the shader model, the resource binding tier, wave operations, 16-bit shader operations, rasterizer ordered views, typed UAV loads of more formats; Vulkan: 64-bit integers in shaders, buffer device address, the descriptor indexing features, BC textures, the bound descriptor sets and push constant size). That line saves the reader from asking you to run a tool to find out.
- A stop of several seconds as a race starts (mostly with the Vulkan graphics API, or while another program keeps the processor busy: a second game, a browser, a capture program): the game was waiting for one shader to be prepared by a background thread that the system was slow to run. The game no longer waits long for it: the thread is given a normal turn after a fraction of a second, and if it is still not done the game prepares the shader itself. The list of shaders prepared before the first frame also holds more of the ones a race needs, so fewer are made in the middle of a race. If it still stops for seconds, send `logs/larecomp_NNN.log`: a `[pipeline] sync wait handover` line says a wait was cut short.

The native render thread now waits for work or the next presentation deadline, reducing idle CPU polling. On a normal fast exit the native renderer can leave final device cleanup to the operating system after the game's shutdown work. That avoids waiting on the graphics driver at close.

The native renderer keeps the current swap chain when the window reports an unchanged size and presentation settings are unchanged. This avoids waiting for the GPU on duplicate resize events.

## Mods

See the full table in [Mod Loader](Mod-Loader#common-failures). Quick checks:

| Symptom | Check |
|---|---|
| Mod not loading | Is it in the folder the loader reads? Only the first of `modloader/`, `mods/`, `models/` is read; the log warns about the others (`<dir>/ is ignored`). |
| Mod loads nothing, old mod still active | `nothing built, model replacement disabled` removes the old archive; otherwise fix the first `[mods] ... :` error line. |
| Character stays the original driver | The asset name must match a shipped one. `<mod>/<asset>: not found in xarchive_cache.rpf` means it does not. The game can switch to a variant; a mesh named `all` replaces every character. |
| Mesh refused as too big | Turn on `model_mods_decimate`, or reduce the mesh yourself. |
| Mod textures wrong on a wheel | Try `model_mods_rim_keep_badge`, and see `model_mods_rim_texture_mode` in [Wheel Mods](Wheel-Mods). |
| Car skipped | See the table in [Car Mods](Car-Mods#failure-modes). |
| `already shipped by another mod, skipped` | Two mods ship the same file path. Remove one. |
| Game crashes at boot after adding many archives | The loader records a crash once nine archives are mounted; music is capped at four archives. |

## Texture mods

| Symptom | Cause |
|---|---|
| Replacement ignored | The file name has no 16-digit hex hash (`carries no texture hash in its name`), or the format is refused (reason logged once per file), or the hash is shadowed by another file (`which wins`). |
| Replacement not used after editing | Reload with the menu row or `texture_reload`. |
| Nothing changes at all | `texture_mods` is false, or the renderer is not the Plume renderer. |

## Custom music

See the troubleshooting table in [Custom Music](Custom-Music#troubleshooting). Common causes: not MPEG-1 at 32, 44.1 or 48 kHz, track too long for the header budget, two files with the same bank name, more than 1785 songs.

## Online

See the troubleshooting table in [Online Play](Online-Play#troubleshooting) and the log reference in [Relay Server](Relay-Server#reading-the-log). A `--join_server` that fails writes its reason to `logs/join_server.txt`; the table under [Joining a server from the command line](Online-Play#joining-a-server-from-the-command-line) says what each reason means.

## Vinyls and photo mode

- Vinyl decals missing outside the editor: leave `vinyl_auto_readback` on.
- Photo preview stale or garbage: leave `photo_auto_readback` on.
- `Import: '<name>' not found in <dir>`: put the `.vgp` in `vinyls/` in the working directory.

## Linux and the Steam Deck

| Symptom | Cause and fix |
|---|---|
| The game does not close when Steam stops it, or on Ctrl+C in the terminal | Steam and the Steam Deck stop a native game with SIGTERM, Ctrl+C in a terminal is SIGINT and closing the terminal is SIGHUP. The game takes all three as a request to quit, the way the pause menu's QUIT does: the frame loop ends, the close work is done, the saves are kept, and the log says `[quit] SIGTERM received` (or the signal's name). Copies of the signal that come within a quarter of a second count as one request (`timeout` sends one to the process and one to its group). A signal that comes more than a quarter of a second after the first (a second Ctrl+C) ends the game at once, with the exit status 128 plus the signal's number: that is the way out of a quit that hangs. A SIGHUP that was ignored when the game started (`nohup`) stays ignored. Windows is unchanged. |
| WEATHER is set to REAL and nothing changes | REAL asks two web services over HTTPS: the first finds your city from your public address, the second gives the weather of the place it found. On Linux and the Steam Deck the game uses the system's libcurl for that (`libcurl.so.4`, or `libcurl-gnutls.so.4`), loaded when it is first needed. If it cannot be loaded the game keeps its own weather and the log says why once, with what the system's loader answered, for example `[RealWeather] the request to https://ipapi.co failed: libcurl could not be loaded (libcurl.so.4: cannot open shared object file: No such file or directory; ...)`. Install your distribution's libcurl package, or the library the answer names (a library missing behind libcurl, the TLS one for example, is named the same way). A failed request is tried again after five minutes, a good answer is used for an hour. |
| The window has a generic icon in the dock or task bar | A desktop shows the icon of the menu entry that the window's app id names. The game's app id is `larecomp`, so the entry it looks for is `larecomp.desktop` (the launcher's menu entry, with `Icon=larecomp`). The game sets the id itself when you start it from a terminal or a Steam shortcut, unless `SDL_APP_ID` is already set to something else, which it leaves alone. The log says which id the window got and the entry that goes with it: `[display] window app id: larecomp (the desktop shows the icon of larecomp.desktop for it)`; with your own `SDL_APP_ID` the line names that id and its entry. |
| The first-run setup or the save import asks for a file and no chooser opens | On Linux they use the system's file chooser (the desktop portal, or `zenity`); GTK is not needed. Where there is neither, the game shows a box to type or paste the file's path (quotes, `~` and `file://` addresses are accepted), and the log says that no file chooser could be opened. |

## FAQ

**Where is my config file?** `larecomp.toml` beside the executable, per the README. It is created and edited by the game; see [Getting Started](Getting-Started).

**Can I set an option without the menu?** Yes, every cvar can be set in `larecomp.toml` or as `--name=value`; see [Settings Reference](Settings-Reference).

**Why is a menu toggle inverted?** Rows backed by `disable_*` cvars show ON when the cvar is false.

**Does a mod change the game's files?** No. Mods are packed into `xarchive_mods.rpf` (and music archives) in the game data folder, mounted last. Shipped archives are never modified.

**How do I turn off all mods?** `model_mods = false` for meshes and files, `texture_mods = false` for textures; or switch single mods off in the [Mod Browser](Mod-Browser).

**Which options need a restart?** Rows with a `(RESTART)` suffix in the menu, and cvars marked "Needs a restart" in [Settings Reference](Settings-Reference).

**Why did PRESET change to CUSTOM?** Editing a setting on one of the four effect pages switches a named preset to CUSTOM and keeps its values as the starting point. Existing files with covered settings and no preset also start on CUSTOM after updating. See [Graphics presets](Settings-Reference#graphics-presets).

**Why has CAR SELF-REFLECTIONS no RAY TRACED value?** The ray traced car effects need a graphics card that can trace rays from a shader: DirectX Raytracing 1.1 (shader model 6.5) on Direct3D 12, or ray queries on Vulkan (Linux, the Steam Deck, or `--graphics_backend=vulkan`; `VK_KHR_ray_query` with `VK_KHR_acceleration_structure`, buffer device addresses and a Vulkan 1.2 driver). The card also needs ray tracing units (the GTX 10 and 16 series and the Radeon RX 5000 series and older have none), the wave (subgroup) operations the ray tracing shaders use (every card that has the rest has them; the log names them when a driver does not), and must not be integrated graphics. Without any of that the row has AUTO, OFF and ON. The log's `[gpu] car ray tracing:` line says whether they are available and, if not, why, and `[gpu] ray tracing tier:` says how well the card traces (none, weak or strong), which is what AUTO uses to pick the ray traced effects. See [Ray traced car effects](Settings-Renderer-Advanced#ray-traced-car-effects). RT SHADOWS, RT CITY REFLECTIONS and RT BOUNCE LIGHT have the same needs and are grey, with NO RT GPU in their label, where the card cannot trace rays.

**Why did the game prepare shaders again after an update?** The shaders are built from your own game files on the first start, and an update that changes the shader packs (the variant pack moved to version 3 in November 2026) builds them once more: a PREPARING CONTENT window says "Updating the shaders from your game files...". It happens once per such update. The packs live in the `cache/shaders` folder (`shader_pack_dir`), and `shader_pack_threads` sets how many threads build them.

During startup pipeline precaching, the renderer also prepares the enabled shader variants that belong to records in the starter list, including car paint variants. This can prevent first-use hitches when those variants appear.

On Vulkan, the game saves compiled pipelines in `cache/vulkan_pso_*.cache` and reuses compatible data on later launches. This can shorten pipeline preparation after the first run. A change of graphics card or driver can require a fresh cache.

**Why do the headlights not light the road, or stutter the first time?** HEADLIGHTS (GRAPHICS > LIGHTING AND SHADOWS) is ON by AUTO except on integrated graphics (a handheld, or the iGPU of a desktop CPU), where AUTO is OFF; set it to ON to try it there. The headlights show only from dusk to dawn, while a car's lights are on. The first time they show, the graphics card builds the lit shaders' headlight variants, which is a short stutter. LIGHT SHADOWS is grey while HEADLIGHTS is off.

**Why do I see no light beams or haze?** VOLUMETRIC LIGHT (GRAPHICS > LIGHTING AND SHADOWS) is MEDIUM on a mid-range card and HIGH on a fast one by AUTO, and OFF on integrated graphics (a handheld, or the iGPU of a desktop CPU); set it to MEDIUM there to try it. By day in clear weather with no light on there is nothing to show, and it is drawn only in the game view, not in the pause menu, the map or the garage.

**Why does REFLECTIONS ON SURFACES do nothing?** AUTO is OFF on every graphics card for now (GRAPHICS > REFLECTIONS > REFLECTIONS ON SURFACES): set it to HIGH or ULTRA. Then it adds sharp reflections to wet roads and sidewalks, glass, metal and water, so it shows little on a dry road: the road's wetness follows the weather and takes about a second to rise or fall. A strong ray tracing card can reflect off-screen city geometry through the ray traced fallback. On roads, sidewalks and in tunnels that fallback skips coarse and placeholder hits. A car's paint and chrome keep their own reflections (CAR REFLECTIONS, CAR SELF-REFLECTIONS). It makes the G-buffer's planes while it is on. See [Reflections on surfaces](Settings-Renderer-Advanced#reflections-on-surfaces).

**Why does a pole in front of my car cast one shadow, not one from each headlamp?** LIGHT SHADOWS (GRAPHICS > LIGHTING AND SHADOWS) is MEDIUM on a mid-range card: each of the two cars it shadows gets one shadow map, made from the middle of its two lamps. HIGH gives your car a map for each headlamp (the other car keeps one) and ULTRA gives a map for each lamp of every car it shadows. The row is grey while HEADLIGHTS is off. See [Headlights and light shadows](Settings-Renderer-Advanced#headlights-and-light-shadows).

**Why are there thin diagonal lines on kerbs and lamp posts at night, or stripes on a wet road?** That was the effects' own noise (ambient occlusion, the bounce light, the contact shadows, the reflections) forming a pattern that averaging could not remove. Each of them now draws its noise from a blue noise tile that changes every frame, so the lines do not stay and nothing slides across the picture. If you still see lines, turn the effect off in the pause menu to find which one draws them (AMBIENT OCCLUSION, CONTACT SHADOWS, BOUNCE LIGHT, REFLECTIONS ON SURFACES) and open an issue with a picture. The DEBUG menu's PICTURE FIXES page can bring the first versions' noise back for a comparison. See [Noise in the effects](Settings-Renderer-Advanced#noise-in-the-effects).

**What does AUTO pick on the Steam Deck?** A fresh configuration starts on VANILLA. For individual rows set to AUTO in CUSTOM, the Deck counts as the Low class (integrated graphics), so AUTO leaves HEADLIGHTS, LIGHT SHADOWS, NEON LIGHT, CONTACT SHADOWS, AMBIENT OCCLUSION, SUN SHAFTS, BOUNCE LIGHT, VOLUMETRIC LIGHT and REFLECTIONS ON SURFACES off, as on any integrated graphics. Three rows get higher values than the Low class's because its GPU can carry them: SHADOW FILTER is SOFT, SHADOW DETAIL is HIGH and ROAD REFLECTIONS is HIGH. In CUSTOM, explicit row choices take precedence over AUTO. The cost of those three on a Deck is not measured; if the game stutters, set those rows by hand and tell us.

**Why does my car's neon not light the road?** NEON LIGHT (GRAPHICS > LIGHTING AND SHADOWS) is ON by AUTO on a discrete graphics card and OFF on integrated graphics (a handheld, or the iGPU of a desktop CPU); set it to ON to try it there. It lights only while a car with its neon lit is in view, and how many cars' neon is lit at once follows LIGHT SHADOWS (two cars on MEDIUM, three on HIGH, four on ULTRA; a car behind the camera takes no place). The first time the neon shows, the graphics card builds the light pass's pipeline, which is a short stutter. See [Neon light](Settings-Renderer-Advanced#neon-light).

**Why is the vendor denoiser missing, grey or asking for a restart?** GRAPHICS > DISPLAY shows DLSS RAY RECONSTRUCTION on GeForce RTX, or AMD FSR RAY REGENERATION on Radeon RX 9000 with Windows 11. Other systems use LARecomp's denoisers. NEEDS DLSS means to select DLSS under UPSCALING. D3D12 ONLY means to use Direct3D 12 for the AMD option. N/A means the hardware, driver or build refused the feature, SETUP points to missing runtime files, and FAILED means the session fell back to its own denoiser. NOT NEEDED means none of the effects the option can clean is active. RESTART on the NVIDIA row means the game needs to restart to load the plugin. AMD's option applies live. See [Denoiser](Settings-Renderer-Advanced#denoiser-dlss-ray-reconstruction-and-amd-fsr-ray-regeneration) for the runtime files.

**Why is RT SHADOWS, RT CITY REFLECTIONS or RT BOUNCE LIGHT grey?** The label says why. NO RT GPU: the graphics card cannot trace rays (the graphics API says so, a Vulkan driver does not offer ray queries or the wave operations the shaders use, or the card has no ray tracing units: the GTX 10 and 16 series and the Radeon RX 5000 series and older). TOO SLOW (GPU TOO SLOW on RT SHADOWS): integrated graphics. NEEDS CAR RT (RT CITY REFLECTIONS): set CAR SELF-REFLECTIONS to RAY TRACED, or to AUTO where that comes to ray traced. RT SHADOWS is also grey, without a value, while CONTACT SHADOWS is off: turn that on. NOT READY (RT CITY REFLECTIONS): the city data cannot be made in this session (the game's archive is not found, or the build failed); the log's `[city hit]` and `[city rt]` lines say why, and `larecomp.exe --build_city_pack` then `--build_city_hit` build it by hand. A grey row keeps the value you set.

**Why does the row say BUILDING DATA?** The game is making the city data from your game files in the background (the launcher's setup normally does it before the first start). The row is not grey: your choice works, and the effect comes in by itself when the files are done. Until then the paint keeps the game's reflection and the shadows are the game's. See [Ray tracing data](Getting-Started#ray-tracing-data).

**What does the log say when RT BOUNCE LIGHT cannot draw?** `[gi] frame N: the probe field stood but its bounce light could not be drawn for 8 frames in a row`: the field idles for 4 seconds and BOUNCE LIGHT takes over. The `[gi apply]` lines before it say why (no G-buffer planes, no pipeline).

**How do I check or rebuild the ray tracing data?** `larecomp.exe --check_city_hit` says whether it is in place and current (add `--check_city_hit_deep=true` to read it all back), and deleting the `city` folder of the shader pack folder (`cache/shaders/city`) makes the game or the launcher build it again. The logs are `logs/city_pack_build.txt`, `logs/city_hit_build.txt` and `logs/city_hit_check.txt`. See [Launch actions that do a job and close](Settings-Reference#launch-actions-that-do-a-job-and-close).

**Why does SIDE MIRRORS say REPLACED?** RT SIDE MIRRORS takes priority where the traced view is enabled. Set RT SIDE MIRRORS to OFF to use SIDE MIRRORS instead. See [Side mirrors](Settings-Renderer-Advanced#side-mirrors).
