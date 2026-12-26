# Vinyls

A car's vinyl layers can be exported to a `.vgp` file, shared and applied to another car. Both happen in the garage's Vinyl Editor (CUSTOMIZE VEHICLE > VINYL EDITOR), with no setting to type. Source: `src/mc_engine/hooks/vinyl.cpp`.

The files live in `vinyls/` in the working directory. The folder is made by the first export.

## Editing with the keyboard

In the Vinyl Editor, WASD or the arrow keys move, resize and turn the vinyl. Page Up, Page Down and the mouse wheel move the camera.

## Export

In **STORE VINYL PACKAGES**, below the save's three package slots, pick **EXPORT TO FILE**. A name window opens with the car's name, for example `lam gallardo 06`; type another name if you want and press Enter. A message box then shows the file's name (`EXPORT SAVED!`).

- The file is `vinyls/<name>.vgp`. An existing file is never overwritten: the export becomes `<name> 2.vgp`, `<name> 3.vgp` and so on.
- `\ / : * ? " < > |` in the name become `-`.
- A car with no vinyls writes nothing and the box says `THIS CAR HAS NO VINYLS.`
- The save's three slots are not touched.

## Import

Put the `.vgp` in `vinyls/` and open **VINYL PACKAGES**. Every file in the folder is a row after the game's own packages and the save's three slots, so press up once from the top of the list to reach the newest. Picking a row applies it to the car like any package: the game asks to overwrite the car's vinyl, and on YES the current layers are replaced and the vinyl is built again.

- The folder is read each time the list opens, so a file dropped in while the game runs shows up the next time.
- Oldest first: the file exported or copied last is the last row.
- An exported file name ending in a date and time (`vinyl_<car>_<YYYYMMDD>_<HHMMSS>`, from older versions) is shown as `<car>  <day> <month> <time>`. Any other name is shown as it is, `_` read as a space. A long name is cut with `..`.
- Up to 100 files are shown. The rest are left out and the log says how many.
- A file is checked when the list is built. A damaged one, or one with a shape the game does not have, gets no row, so a row that is shown can always be applied.
- A layer past the car's cap for its surface is dropped (see `extra_vinyl_layers` below). The log says how many.
- A design made on one car can sit differently on another, since the cars' shapes differ. On the same car it comes back as it was exported.

Files written by the old `export_vinyl` setting have the same format and import the same way.

## Settings

| Cvar | Type | Default | Menu |
|---|---|---|---|
| `extra_vinyl_layers` | bool | `false` | EXTRAS > EXTRA VINYL LAYERS (restart), shown only while the option is already on |
| `vinyl_auto_readback` | bool | `true` | no |

`extra_vinyl_layers` raises the front and rear bumper caps from 16 to 31 layers each (caps then 64/64/64/31/31). Top and side stay at 64 because the game's composite pipeline hard-caps one surface at 64 layers; more overflows and crashes. Existing garage and online cars stay compatible because bumpers keep their 5-bit save field.

`vinyl_auto_readback` (leave on) briefly enables the GPU resolve readback for about 1.5 seconds around each vinyl composite, so decals appear outside the Vinyl Editor, and keeps it off while racing.

## `.vgp` format

Header fields are little-endian 32-bit values. Layer bytes are copied verbatim from game memory (big-endian inside), so a round trip is lossless.

```text
u32 magic ("RXVG")   u32 version (1)
u32 name length, then the car name bytes
u32 surface count (5: top, side, side, front bumper, rear bumper)
per surface:
  u32 cap            capacity of that surface when exported
  u32 used           number of used layers
  per used layer:    u32 local index, then 20 raw layer bytes
```

The file's cap is not used on import: layers are placed by the caps of the running game.

## Log messages

| Log message | Cause |
|---|---|
| `[Vinyl] Package list: N of M .vgp file(s) shown.` | Written each time **VINYL PACKAGES** opens. M minus N files were damaged or left out. |
| `[Vinyl] Package list full: N .vgp file(s) not shown.` | More than 100 files in `vinyls/`. |
| `[Vinyl] <file> is not a RexGlue .vgp (bad magic).` | Not a vinyl package. No row. |
| `[Vinyl] <file>: file format vN (reader is vM); reading anyway.` | Version differs; the file is still listed. |
| `[Vinyl] <file> is truncated.` / `truncated surface N.` / `truncated layer data (surface N).` | Damaged file. No row. |
| `[Vinyl] <file>: unexpected surface count (N).` | Header does not match. No row. |
| `[Vinyl] <file> is damaged (surface N, layer L); not used.` | A layer names a shape the game does not have. No row. |
| `[Vinyl] Applied N layers (D over-cap dropped), made for '<car>'.` | A file was applied. |
| `[Vinyl] Export: N layers on the car (top/side/side/front/rear), U left out as unknown.` | Export taken; unknown layers are not written. |
| `[Vinyl] Exported to <file>` | Export written. |
| `[Vinyl] Export: could not write <file>.` | `vinyls/` is not writable. The box says `COULD NOT SAVE THE FILE.` |
| `[Vinyl] Export: no car.` | No car loaded. |

## Other vinyl cvars

MANAGE VEHICLES and the Vinyl Editor rebuild vinyls up to 32 layers a frame, so designs with many layers appear sooner. `vinyl_layers_per_frame` sets the pace and `vinyl_shape_prefetch` sets how many upcoming shapes are kept ready (16 by default).

`dump_vinyl_shapes` and `capture_vinyl_shapes` are development tools that write shape catalogs to `vinyls/`. See [Settings Reference](Settings-Reference#mclagarage-9) for the full rows.
