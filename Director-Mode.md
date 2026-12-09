# Director Mode

Use the trailer toolkit's Director panel to set up a shot in the running game. Put camera keys on a timeline, place cars and give them routes, then record a take. Save your game first. Director is a debug tool and can change the running game's state.

See `src/mc_engine/ui/director_panel.h` and `documentation/DEBUG.md` in the LARecomp repository.

## Open and close the panel

- Press **Ctrl+F12** to toggle the panel. You can rebind it with `ui.bind.mcla_director`. Move the pointer off the dock before using the shortcut to close it.
- For the menu route, set `debug_menu = true` in `larecomp.toml` before launch. You can also start the game with `--debug_menu` or set `REX_DEBUG_MENU=1` before launch. In the pause menu, go to **DEBUG > TOOLS > DIRECTOR PANEL**, turn it on and return to the game. The same row turns it off. [Debug menu settings](Settings-Reference#debug-menu)
- Set `mcla_director_panel = true` in `larecomp.toml` to open it at startup. If the Director is off when you open the panel, click **SWITCH THE DIRECTOR ON**. **CLOSE** closes the panel.

## The dock

The dock sits at the bottom of the picture and scales with the window. **SIZE** cycles through Small, Normal and Tall. **COLLAPSE** leaves the top bar visible. Click **SHOW** to expand it. The footer, **WHAT I DID**, shows the last command and the latest message.

The timeline always has a **CAMERA** lane. Each car gets its own lane when it has keys. **WORLD**, **HUD**, **CAPTURE**, **MARKS** and **OTHER** appear when the scene has those events. Click a lane title to fold or unfold it. **- LANES** folds all lanes except **CAMERA**, and **+ LANES** opens them again. Lower lanes can fold automatically when space is tight.

Use the arrows at the ends of the tab strip to reach tabs that are out of view.

| Tab | What you can do |
|---|---|
| **CAMERA** | Switch between the free, scene and game cameras. Add, update and adjust camera keys. |
| **RIGS** | Add preset camera setups, such as a chase or orbit camera, and adjust their sliders. |
| **CARS** | Pick a model, spawn it at the crosshair, move it, and edit its heading or paint. |
| **PATHS** | Record a drive or drop and edit waypoints. Assign a route to a car. |
| **TAKE** | Choose the frame rate, output format, name and time range. Render the take. |
| **AGENT** | See connected tools and recent commands, review proposals, or enter a command. |
| **WORLD** | Preview a graphics preset or key it and its label on the timeline. |

External tools can send the same Director commands as the panel. [Director protocol](https://github.com/mzzvxm/LARecomp/blob/main/documentation/DIRECTOR-PROTOCOL.md)

## Controls

| Free camera | Action |
|---|---|
| W / A / S / D | Move forward / left / back / right. |
| Q / E | Move down / up. |
| Hold Shift / Ctrl | Move faster / slower. |
| Hold right mouse button over the picture and move the mouse | Look around. |
| Mouse wheel over the picture | Change flight speed. |
| Z / X | Tilt left / right. |
| R | Level the horizon and reset zoom. |
| `+` (the `=` key) / `-` | Zoom in / out. |

| Panel shortcut | Action |
|---|---|
| Space | Play or pause the scene. |
| Home | Restart the scene. |
| `,` / `.` | Step back / forward one frame. |
| K | Add a camera key at the playhead. |
| `[` / `]` | Go to the previous / next camera key. |
| Delete | Delete the selected key. |
| F | Toggle the free camera. |
| G | Toggle guides in the picture, including camera and car paths. |
| Tab | Hide or show the dock and its guides. |
| Ctrl+Z / Ctrl+Y | Undo / redo scene edits. The bar also has **UNDO** and **REDO**. |
| Esc | End the waypoint tool. |

F2, F4, F9, F10 and F11 still work. Move the pointer off the dock if it has captured the keyboard. **GAME KEYS** passes keys to the game over the dock and suspends the panel shortcuts while checked.

| Controller while flying | Action |
|---|---|
| Left / right stick | Move / look. |
| Right / left trigger | Rise / descend. |
| Hold L3 / R3 | Move four times faster / at quarter speed. |
| D-pad left / right | Decrease / increase flight speed one step. |
| Hold D-pad up / down | Zoom in / out. |
| Hold LB / RB | Tilt left / right. |
| Y | Level the horizon and reset zoom. |
| Back + A | Start or stop recording the camera flight. |
| Back + X | Return the free camera to the game's camera position and view. |
| Back + Y | Mark a cut in the flight recording. |
| Back + B | Add a camera key with the Director on. |
| Back + LB / RB | Go to the previous / next camera key. |
| Back + Start | Play or pause the scene. Start alone opens the game's pause menu. |
| Back + D-pad right / up | Step forward one frame / render the take. |

## Your first shot

1. Load a save, get onto the road in free roam and open the panel. Under **NEW SCENE**, enter `first-shot` and set **END (SECONDS)** to 12, then click **CREATE**. If a scene is already open, click **NEW SCENE** first. A taken name shows **NAME TAKEN**; choose another. Names use 1 to 64 ASCII letters, digits, hyphens or underscores, excluding reserved device names. The new file goes in `scenes` under the working folder. If the message says the write root does not include it, set `mcla_director_root` to include that folder. The scene starts after the free camera takes over; if that takes more than ten seconds, it starts with the current camera and shows a notice.

2. Click the start of the timeline ruler to hold the playhead at 0. If the scene already ended, click **RESTART** first. On **CAMERA**, click **FREE**. Fly to frame your opening view, then click **ADD KEY HERE** or press **K**. Click the ruler around 6 seconds, fly to frame the next view, and add a second key.
3. Click **SCENE** on the **CAMERA** tab to see the keyed camera. Drag along the ruler to scrub, or move the playhead to the start and click **PLAY**. Drag a key to change its time. Right-click a camera key to set **EASE**, which controls how the move starting at that key speeds up or slows down.
4. Scrub back to about 1 second. Switch back to **FREE** and aim the camera along a flat stretch of road. In **CARS**, choose a model, leave **SPAWN AT 0** checked, and click **SPAWN HERE** with the crosshair on the road. The car faces the direction the camera is pointing. Wait for it to finish loading.
5. In **PATHS**, enter a name in **ROUTE**, check **DROP WAYPOINTS**, and click the road in the picture. Start near the spawned car and drop at least two points at least a metre apart. Press **Esc** when done. To record a driven route instead, choose **GAME** on the **CAMERA** tab, play the scene, and name the recording at the bottom of **PATHS**. Click **RECORD A DRIVE (PLAYER)**, drive a short stretch, then click **STOP**.
6. Scrub to when the car should start moving. With the spawned car selected in **CARS**, pick the route in **PATHS** and click **USE ON SELECTED CAR**. Switch to the **SCENE** camera and preview again. Successful edits are already saved to `first-shot.scene`.
7. In **TAKE**, choose an **FPS** and **SINK**, then set **IN** and **OUT** in seconds or click **WHOLE SCENE**. Set **NAME** if you want a different folder name. Click **RENDER TAKE**.

## Graphics preset tracks

On the native renderer, open **WORLD** and choose a **PRESET**. **SET NOW** previews it until the next preset key, a seek or scene unload. **ADD PRESET KEY** saves the choice at the playhead. Set **ON-SCREEN PRESET LABEL** and click **ADD LABEL KEY** to save its visibility at the playhead. Unloading the scene restores your graphics settings.

Wait for **ACTIVE PRESET** to finish **WARMING** before filming. ENHANCED RT needs ray tracing support. In developer builds, **Ctrl+F1** cycles the available named presets. Rebind it with `ui.bind.mcla_director_preset`. For separate takes of the same shot in each preset, see the [Director protocol](https://github.com/mzzvxm/LARecomp/blob/main/documentation/DIRECTOR-PROTOCOL.md#graphics-presets).

## Stock player vehicle and stills

While driving in unpaused free roam, use `cars.list catalogue=true` to find stock vehicle names, then enter `car.player_model model=<name>` on the **AGENT** tab. Add `paint=<number>` for a paint seed from 0 to 9999. Use `car.player_model restore=true` to restore the original garage car; ending the scene also restores it.

For `shot.schedule`, give each still a time that rounds to a different millisecond and falls on a different update of the scene's fixed step. The command refuses a collision before scheduling any stills.

## Scene and take files

The panel saves edits to the `.scene` file you loaded. New routes go in `routes/<name>.route` beside it. Keep the scene and its routes together. To reopen a scene, set `mcla_scene` in **F4** to its full path or a name in the working folder or its `scenes` subfolder. The `.scene` extension is optional when entering the name. Every panel action is also a line of the scene file, so scenes can be written or edited by hand: see [documentation/SCENE-AUTHORING.md](https://github.com/mzzvxm/LARecomp/blob/main/documentation/SCENE-AUTHORING.md).

**TAKE** offers 24, 25, 30, 60 and 120 FPS. It defaults to 60 FPS and the `png` sink. The game advances one step per output frame at that rate. **IN = PLAYHEAD** and **OUT = PLAYHEAD** use the current timeline time for the range. **OUT** is the end of the range and must be later than **IN**.

| Sink | Output |
|---|---|
| `ffmpeg` | `video.mkv` with lossless FFV1 video by default. |
| `png` | One image per frame in `frames/`, starting at `f000000.png`. |
| `raw` | Uncompressed BGRA frames in `video.bgra`. |
| `none` | Frame counts and timing. Video frames are discarded. |

Both `ffmpeg` and `png` need ffmpeg. Set `mcla_capture_ffmpeg` to the executable's full path, or leave it as `ffmpeg` if the executable is on your PATH. Takes also write `take.json`, `frames.csv` and a copy of the scene as `scene.scene`. When audio capture is on and available, sound goes to a separate `audio.wav`.

Take folders go under `mcla_capture_dir`. By default, look in `captures/<take-name>` in the game's working folder. `mcla_capture_out`, if set, specifies the exact take folder. The **TAKE** tab shows **LAST TAKE** with its path. On Windows, click **OPEN FOLDER** to open it. [Full cinematic settings](Settings-Reference#mclacinematic-49)

For renderer comparisons, a take can export reflection data, light beams or sunbeams as separate buffers. [Visual comparison captures](Debug-Options#visual-comparison-captures)

## Work with an agent

An AI agent (or any script) can work on a scene with you through the same Director commands as the panel. The helper tools are in `tools/director` in the LARecomp repository. They need Python 3.10 or newer. [Quick start](https://github.com/mzzvxm/LARecomp/blob/main/tools/director/README.md)

1. Start the game with the Director listening: run `python -I -B tools/director/scene_tool.py launch --exe path/to/larecomp.exe` from the checkout, or start the game yourself with `--mcla_director=true --mcla_director_info=director.json`. The game listens on this PC only and writes `director.json` beside the executable. Keep that file local: it holds the connection token.
2. Load a save and get onto the road in free roam.
3. Point the agent at `tools/director`, the [scene authoring guide](https://github.com/mzzvxm/LARecomp/blob/main/documentation/SCENE-AUTHORING.md) and the [Director protocol](https://github.com/mzzvxm/LARecomp/blob/main/documentation/DIRECTOR-PROTOCOL.md), and tell it where `director.json` is.

Then choose who leads:

- **You lead** in the panel, and the agent lints the saved scene or suggests edits.
- **The agent leads**: it edits the scene file, which the game reloads in place, or sends a proposal that you review on the **AGENT** tab.
- **The agent works alone**: it starts from a recipe, lints, previews stills and renders a take in the running game.

## Limits and troubleshooting

- No scene or camera control? Load a valid `.scene` file, load a save and return to the road. Look in the game log for `[scene]` file errors.
- Crosshair cannot place a car? Aim at a loaded stretch of road. A spawn can take a few seconds.
- Car floats on a hill? A kinematic car needs height in the fourth column of its route on slopes. Use flat ground for the first shot.
- **SCRUB NOT EXACT** means traffic, pedestrians or AI-driven cars can differ between scrubbing and the take. Effects can also take a few frames to settle after a cut.
- For a take, use the native renderer with SDR output and frame generation off. Leave the scene file alone while the take renders.
- A failed or incomplete take has details in `take.json`. For the `ffmpeg` and `png` sinks, also check `ffmpeg.log`.
