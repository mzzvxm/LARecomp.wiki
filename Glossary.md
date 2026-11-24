# Glossary

Terms as this project uses them. Each entry names where the meaning is stated.

| Term | Meaning | Source |
|---|---|---|
| MCLA | Midnight Club: Los Angeles (Complete Edition), the game. Also the prefix of many cvars, environment variables and log tags. | README |
| LARecomp | This project: a static recompilation of MCLA for Windows x86-64. | README |
| Static recompilation | Translating the Xbox 360 PowerPC code in `default.xex` into native C++ at build time. No emulator or interpreter runs the game code. | README |
| ReXGlue SDK | The toolkit and runtime LARecomp is built on (file I/O, GPU commands, audio, threading). Version 0.11.0 per the README (LAR-RXSDK, branch LARecomp); the runtime is a set of DLLs (modules) that the program loads at start. | README |
| Guest, host | Guest is the recompiled game and its memory; host is the PC process around it. | `src/larecomp_guest.h` and hook comments |
| `default.xex` | The game's executable. Must be in the game data folder. | `src/larecomp_app.cpp` |
| Game data folder (`game_data_root`) | Folder holding `default.xex` and the `xarchive_*.rpf` archives. | [Getting Started](Getting-Started) |
| User data root (`user_data_root`, `app.user_root` in 0.11) | Folder for saves, shader cache and related user files. | `src/larecomp_app.cpp` |
| cvar | A named setting registered with a `REX_SETTING` row, settable in the pause menu, on the command line (`--name=value`) or in `larecomp.toml`. LARecomp's are `larecomp.<name>`, and the flat `<name>` works too. | README, [Settings Reference](Settings-Reference) |
| `larecomp.toml` | The saved settings file. Flat `key = value` lines; the game edits only the lines it changes. | `src/mc_engine/core/config_save.cpp` |
| Live, restart-only, startup-only, debug-only | A setting's lifecycle, the `kRequiresRestart`, `kInitOnly` and `kDebugOnly` traits of its `REX_SETTING` row. A live one (no trait) changes while the game runs; a restart-only one takes effect on the next launch; a startup-only one cannot change once the game has started (`debug_menu`, `gpu.driver`); a debug-only one lasts one session and is never written to `larecomp.toml`. | `src/settings/generated/` |
| Pause menu | In-game menu: Options, then the Settings tab, with the hubs RECOMP SETTINGS, GRAPHICS, GAMEPLAY, CONTROLLER, INTERFACE and EXTRAS. | `src/mc_engine/menus/pause_menu.cpp` |
| Real frame delta | `real_frame_delta`: feed the simulation the measured frame time instead of the fixed 30 Hz timestep. Not a frame rate cap. | README |
| FPS limit | `fps_limit`: the wall-clock frame cap. 0 is uncapped. | README, `src/mc_engine/hooks/frame_timing.cpp` |
| Hitch clamp | Cap on how far one frame can advance the clock (`MCLA_MAX_FRAME_MS`, default 125 ms, 16 to 1000). | README |
| vblank | The display refresh interrupt of the guest. A broken vblank timer in the SDK is behind the long-session frame rate collapse. | README |
| Xenia renderer | The SDK's own GPU emulation, kept as the hidden compatibility renderer for graphics cards the Plume renderer will not run on: no ambient occlusion, HDR, upscalers or frame generation, and a lower frame rate. It is chosen with `gpu.driver` (`d3d12`, `vulkan`, or `any` for the API of the platform). A player meets it in the "could not start" box, the shader build's failure dialog and an offer after two failed starts; a tester uses the debug menu's RENDERING > RENDERER row. | `src/mc_engine/menus/debug_menu_pages.cpp`, `documentation/RUNNING.md` |
| Plume renderer (NATIVE) | LARecomp's own renderer in `src/gpu`, built on the Plume rendering library; the menu calls it NATIVE. It is the default (`gpu.driver = larecomp`). Texture mods require it. | `CMakeLists.txt`, `src/gpu/` |
| Legacy native runtime | The older `src/native_gfx` renderer. The menus no longer offer it, and the 0.11 build does not contain it (CMake option `LARECOMP_NATIVE_GFX_LEGACY`, off). | `src/mc_engine/menus/pause_menu.cpp`, `CMakeLists.txt` |
| EDRAM | The console's embedded GPU memory; the renderers emulate it. `single_tile` renders in one predicated-tiling tile instead of two. | `src/mc_engine/hooks/graphics.cpp` |
| MSAA, FXAA, SMAA | Anti-aliasing modes. `disable_msaa` turns MSAA off; `mcla_gpu_aa` selects `off`, `fxaa` or `smaa` on the Plume renderer. | `src/mc_engine/menus/pause_menu.cpp` |
| FSR, CAS, DLSS, Ray Reconstruction | Upscaling and sharpening. On the Plume renderer the UPSCALING row (`mcla_gpu_upscaler`) picks FSR1, FSR 3.1, FSR 4, DLSS or off; the Xenia renderer has no upscaler (`present_effect`, the SDK presenter's choice, was removed in 0.11). DLSS Ray Reconstruction (DLSS RR in the menu) is NVIDIA's denoiser and upscaler in one, for the ray traced effects: the DENOISER row. AMD FSR Ray Regeneration (FSR RAY REGEN in the menu) is AMD's denoiser for the same effects on a Radeon RX 9000 series card: it cleans the noise before the upscaler runs and does no upscaling itself. | `src/mc_engine/menus/pause_menu.cpp`, `src/gpu/denoiser_setting.h` |
| LOD | Level of detail. `lod_city_scale` and `lod_traffic_scale` scale it. | `src/mc_engine/hooks/graphics.cpp` |
| Impostor | A flat stand-in drawn for distant trees. `perf_no_impostors` and `disable_imposter_shadows` relate to them. | `src/mc_engine/hooks/graphics.cpp`, `render_phases.cpp` |
| G-buffer | Extra images of a frame's surfaces (their normal, albedo and material) that the lit shaders write beside the colour, for the effects that need to know what a pixel is: the occlusion's and the bounce light's normals, the light pass, REFLECTIONS ON SURFACES, RT BOUNCE LIGHT and DLSS Ray Reconstruction. They are made only while one of those is on. | `src/gpu/gbuffer.cpp`, [Settings Renderer Advanced](Settings-Renderer-Advanced) |
| Light pass | The deferred pass that adds a light to the picture from the G-buffer and the depth, one draw for each light, in place of the lit shaders. It lights a car's neon underglow, and on request the headlights, the police bars and the cars' other lamps (DEBUG > RENDERING). | `src/gpu/local_lights.cpp`, [Settings Renderer Advanced](Settings-Renderer-Advanced#one-list-of-lights-and-the-light-pass) |
| Screen-space reflection | A reflection found by tracing a ray through the picture itself, so it can only show what is on the screen. REFLECTIONS ON SURFACES is one; the game's own reflection stays where a ray finds nothing. | `src/gpu/ssr.h`, [Settings Renderer Advanced](Settings-Renderer-Advanced#reflections-on-surfaces) |
| Ray traced, RT | Found by tracing rays through a structure of the scene's triangles on the graphics card (DirectX Raytracing 1.1 on Direct3D 12, ray queries on Vulkan). The rows with RT in their name, and RAY TRACED on CAR SELF-REFLECTIONS, are the ones that need it. | [Settings Renderer Advanced](Settings-Renderer-Advanced#ray-traced-car-effects) |
| Ray tracing tier | none, weak or strong: how well the graphics card traces rays, found once when the device opens (by the card's name and id, and a short benchmark on the first start). The ray traced rows' AUTO values follow it. | `src/gpu/rt_tier.h`, [Settings Renderer Advanced](Settings-Renderer-Advanced#ray-traced-car-effects) |
| City pack, hit data (ray tracing data) | Files built on your PC from your own game files in `cache/shaders/city`: the city's geometry and lamps (the pack), its surfaces (the hit file) and its pictures (the texture file), about 500 MB in all. RT SHADOWS, RT CITY REFLECTIONS and RT BOUNCE LIGHT read them. | [Getting Started](Getting-Started#ray-tracing-data), `src/citypack/` |
| Denoiser | The filter that cleans the grain out of an effect that traces few rays a pixel. DLSS Ray Reconstruction (NVIDIA), AMD FSR Ray Regeneration (Radeon RX 9000 series) or the game's own (the DENOISER row). | `src/gpu/denoiser_setting.h` |
| Probe field | How RT BOUNCE LIGHT works: probes laid round the camera in cascades (2, 4 and 8 m apart at HIGH) collect the light of the city's triangles, and the picture reads them where it needs bounce light. | `src/gpu/gi_field.h`, [Settings Renderer Advanced](Settings-Renderer-Advanced#ray-traced-city-shadows-reflections-bounce-light) |
| Rubberband | The game's system that makes computer-controlled opponents catch up or hold back. | `src/mc_engine/hooks/rubberband.cpp` |
| Mid-asm hook | An engine patch declared as `[[midasm_hook]]` in `larecomp_config.toml` and implemented in `src/mc_engine/hooks/`. | README |
| Codegen | `rexglue codegen larecomp_manifest.toml`, which writes the recompiled sources. Never edit its output. | README |
| Cvar category | The `category` string of a cvar's `REX_SETTING` row (`src/settings/generated/settings_meta.inc`), for example `MCLA/Camera`; [Settings Reference](Settings-Reference) groups by it. | `src/settings/generated/` |
| Mod folder | `modloader/`, `mods/` or `models/` beside the executable; the first present is read. | `src/mc_engine/modloader/modloader.h` |
| Mod | A subfolder of the mod folder. Its name is used in logs and by the mod browser. | [Mod Loader](Mod-Loader) |
| `xarchive_mods.rpf` | The archive the loader builds from mods and mounts last, so its files win. | [Mod Loader](Mod-Loader) |
| `xarchive_cache.rpf` | The shipped archive the loader reads as the template for meshes. | `src/mc_engine/modloader/modloader.cpp` |
| RPF | The game's archive container, extension `.rpf`. Mounted in a list at one mount point; the last mounted wins per file. | `modloader.h` |
| Resource / RSC5 | The game's packed resource format (header plus virtual and physical segments). A mod file starting with that header is packed as a resource. | `src/mc_engine/modloader/rsc5.h` |
| Drawable | A mesh resource the game draws. Mesh mods are baked into drawables. | `modloader.h` |
| Donor | A shipped asset a new car or wheel is built from. Named in `parts.txt` (`donor`) or in a `.donor` sidecar. | [Car Mods](Car-Mods), [Wheel Mods](Wheel-Mods) |
| Slot | One of the 55 part kinds of a car, with an index 0 to 9 and three LODs. | [Car Mods](Car-Mods) |
| `parts.txt` | The file in a car folder mapping slots to model groups and carrying reserved directives. | [Car Mods](Car-Mods) |
| Rim | A wheel. `rims/` holds wheel mods. | [Wheel Mods](Wheel-Mods) |
| `all` | The reserved asset name that stands in for every character or every wheel. | [Mod Loader](Mod-Loader) |
| Sidecar | A small file next to a model that adds information (`.donor`, `textures/`). | [Mod Loader](Mod-Loader) |
| Raw file | A file under `<mod>/files/`, copied into the archive under the same relative path. | [Mod Loader](Mod-Loader) |
| Content hash | XXH3-64 of a texture's base level bytes; the 16 hex digits at the end of a replacement file name. | [Texture Modding](Texture-Modding) |
| Dump | Texture files written to `textures_dump/`. | [Texture Modding](Texture-Modding) |
| Sector | A streamed chunk of the city. Breakable props are tied to a sector by name. | [Map Mods](Map-Mods) |
| Glow | A light flare drawn by the game's glow renderer. | [Map Mods](Map-Mods) |
| Light grid | The per-pixel night lighting structure over a rectangle of the city; mods add a second one. | [Map Mods](Map-Mods) |
| Blue noise | A fixed table of numbers with no pattern at any scale, used to place the few rays or samples that ambient occlusion, the bounce light, the contact shadows, the reflections, the sun shafts, the fog and the ray traced effects take at each pixel. The renderer steps through it by a different amount every frame, so the noise changes at every frame, never forms a lattice and never slides, and a blur or an average over frames removes it. | `src/gpu/blue_noise.h`, [Settings Renderer Advanced](Settings-Renderer-Advanced#noise-in-the-effects) |
| Temporal history | The last frame's finished result of an effect, kept so that this frame's noisy one can be averaged with it (moved to where each pixel was a frame ago, and dropped where it no longer fits). With a temporal upscaler the upscaler keeps it; without one the contact shadows, the sun rays, the sun shafts and the car reflection cone keep their own. | `src/gpu/noise_resolve.h`, [Settings Renderer Advanced](Settings-Renderer-Advanced#noise-in-the-effects) |
| Warp point | A named location in a mod's `warps.txt`. | [Map Mods](Map-Mods) |
| Menu camera | The camera shot behind the front-end menus; slots 0 to 63. | [Menu Cameras](Menu-Cameras) |
| Vinyl | A decal layer on a car. `.vgp` is the export format. | [Vinyls](Vinyls) |
| Wave bank | The streaming audio container for a song. Custom MP3s are wrapped into banks. | [Custom Music](Custom-Music) |
| Cue | The sound object that plays a bank. | `src/mc_engine/music/custom_music.h` |
| Radio manager | `MUSIC_0_MANAGER`, the game object listing radio songs in seven genre groups. | `src/mc_engine/music/custom_music.cpp` |
| Debug option | One of the game's developer command-line options, reactivated through `debug_options.txt`. | [Debug Options](Debug-Options) |
| Relay | Server that forwards System Link packets between players over UDP and assigns each a virtual IP. See [Relay Server](Relay-Server). | `src/mc_engine/online/relay_server/relay_server.cpp` |
| Master server | Server that lists relays for the browser and keeps the nick registry. See [Master Server](Master-Server). | `src/mc_engine/online/master_server/` |
| Server browser | In-game window (F6) listing relays and their rooms. See [Online Play](Online-Play). | `src/mc_engine/online/server_browser/` |
| vip | Virtual IP a relay assigns to a peer as its identity. | `src/mc_engine/online/relay_server/relay_server.cpp` |
| Room | The peers of one relay that exchanged game data in the last 20 seconds. | `src/mc_engine/online/relay_server/relay_server.cpp` |
| Nick, nick check | A gamertag, and the relay option that admits it only from a PC that proved ownership on the master. | [Online Play](Online-Play) |
| Recovery code | Code shown once that moves a nick to another PC after a hold the owner can cancel. | [Online Play](Online-Play) |
| Join argument | `--join_server=host[:port]`, with `,race` or `,room:<gamertag>` after it for a race or a friend's room: a launch argument that goes online on that server for one run and joins it by itself. Its result is in `logs/join_server.txt`. | `src/mc_engine/online/server_browser/join_server_core.h`, [Online Play](Online-Play#joining-a-server-from-the-command-line) |
