# Photo Mode

Photo mode and the photo album are the game's own; LARecomp adds fixes and a trace. Source: `src/mc_engine/hooks/photo_mode.cpp`, `src/mc_engine/hooks/photo_album.cpp`. There is no mod-facing file format for photos in this repository.

## What is fixed

The game takes its picture on the CPU: it locks the front buffer and encodes it as a JPEG. The picture therefore needs the GPU's resolve copied back to guest memory. A global readback would stall every resolve of every frame, so LARecomp asks for a readback of the two front buffers for a few frames around each shot.

The album is paced separately: every Flash movie steps once per rendered frame, so above 30 FPS the gallery would play fast; the `ui_movie_pacing` cvar (a string, default `PHOTOALBUMMOVIE`, in `src/mc_engine/hooks/ui.cpp`) paces it and leaves captures alone.

With the native renderer, enabled lighting, light beams and surface reflections stay visible when moving from pause to photo mode. Ray traced ambient occlusion and bounce light can run in photo mode when their city data is ready. See [Settings Reference](Settings-Reference#pause-menu-layout) for the graphics rows.

On a screen that isn't 16:9, the photo in the album is the middle 16:9 part of the picture. Before LARecomp 1.0.2 it came out squeezed or stretched. To keep the whole picture, press **X** for **EXPORT PHOTO** in photo mode: it saves a PNG in the `LARecomp` folder inside your Pictures folder. This needs the native renderer. Before LARecomp 1.0.3, Linux and Mac photos went to `~/.local/share/larecomp/photos`.

## Mouse controls

Hold either mouse button and drag to move the photo camera. Drag sideways in the pause menu to enter photo mode. The same drag turns the garage camera. `mouse_menu_drag` is on by default.

## Options

All of these are cvars with no pause menu row. Full rows in [Settings Reference](Settings-Reference#mclaphotomode-5).

| Option | Default | Effect |
|---|---|---|
| `photo_auto_readback` | `true` | Fix for previews that show an old frame or garbage. Leave on. |
| `photo_album_keep_new_preview` | `true` | While choosing the slot for a new photo, the album shows the photo just taken instead of the last saved one the cursor passed over. |
| `photo_readback_debug` | `false` | Logs album state-machine phase transitions and the front buffer addresses the readback is armed for. |
| `photo_album_export` | `true` | The album's PUBLISH ALBUM button becomes EXPORT ALBUM: it saves every photo in the album as a JPEG in `photo_album_export_dir` instead of uploading the album to the Social Club, which is closed. Photos already in the folder are not written twice. |
| `photo_album_export_dir` | empty | Folder EXPORT PHOTO and EXPORT ALBUM write to. Empty means the `LARecomp` folder inside your Pictures folder. |

`photo_ui_trace` (default `false`, debug-only, category `MCLA/Diagnostics`) logs the UI statechart while the album scene is up (photo mode, the album, the Rate My Ride snapshots). It is silent everywhere else.

## Troubleshooting

- Preview is stale or garbage: confirm `photo_auto_readback` is `true`. Turn on `photo_readback_debug` to see whether the resolve that fills the front buffer lands in the armed range.
- Gallery plays too fast above 30 FPS: paced by `ui_movie_pacing`; see [Settings Reference](Settings-Reference#mclaui-13).
