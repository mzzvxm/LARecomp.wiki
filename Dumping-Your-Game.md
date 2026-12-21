# Dumping Your Game

LARecomp ships no game data. This page covers getting it from your own disc of Midnight Club: Los Angeles Complete Edition (USA and Europe, title ID `545407F8`) and handing it to the game.

Only dump a disc you own. Do not share the dump. This project gives no download links and no help with copies you did not make.

Source: the accepted formats come from `src/isoinstaller/larecomp_iso_installer.cpp`. The dumping tools are third-party projects: check their own documentation, which may have changed since this page was written.

## What LARecomp accepts

Either of these works:

| What you have | What to do with it |
|---|---|
| An Xbox 360 ISO that holds the game partition: a full Redump-style dump or an XISO (game partition only) | Select **Choose the disc image** in the launcher |
| A folder with the files already extracted from the disc | Select **Choose a folder** in the launcher |

The folder needs `default.xex`, `xarchive_cache.rpf`, `xarchive_audio.rpf` and `xarchive_audlo.rpf`, along with everything else on the disc. Copy the whole disc, not only these files.

## Image formats

| Name | What it holds | Notes |
|---|---|---|
| Redump ISO | The video partition and the game partition in one file | What a full PC dump aims for. The wizard finds the game partition inside it. |
| XISO | Only the game partition | Smaller. Uses the Xbox filesystem (XDVDFS), which Windows cannot open by itself. |
| Extracted folder | The files of the game partition | Select the folder directly in setup. |

The wizard looks for the game filesystem at the start of the file (XISO) and at the fixed offsets used by full dumps (`kPossibleGameOffsets`), so the image does not have to be converted first.

## Why a normal PC drive is not enough

An Xbox 360 game disc shows an ordinary PC drive only a small video partition. The game partition needs either a PC drive with suitable custom firmware, or an Xbox 360 console that can copy the disc. An image made with a normal drive and an ordinary burning program does not contain the game, and the wizard rejects it.

## PC drive with custom firmware

[redumper](https://github.com/superg/redumper) is a command-line dumping tool for Windows, Linux and macOS. It dumps Xbox 360 discs with a compatible drive running **Kreon** or **OmniDrive** firmware. [MPF](https://github.com/SabreTools/MPF) is a graphical front end that can drive it.

### Choosing the drive

| Firmware | Drives | Where to check |
|---|---|---|
| OmniDrive | Hitachi-LG drives with the MediaTek MT1959 chip. Its README says the LG BU40N 1.00 base should work with all slim drives and the ASUS BW-16D1HT 3.02 base with all desktop drives, and gives no model-by-model list. | [OmniDrive](https://github.com/RibShark/OmniDrive) |
| Kreon | Some older TSSTcorp (Toshiba Samsung) DVD drives. One guide lists SH-D162D, SH-D163A and SH-D163B, among others. | [Redump drive compatibility](http://wiki.redump.org/index.php?title=Optical_Disc_Drive_Compatibility:_Xbox_(original)_%26_Xbox_360), [ainex dumping guide](https://ainex-project.github.io/wiki/faq/quickstart/dumping) |

Check the exact model and revision against the firmware project before buying a drive or flashing one. OmniDrive builds its patched firmware from the matching stock files, and recommends flashing with `sdftool`, which comes with MakeMKV.

> [!WARNING]
> Flashing drive firmware can permanently damage a drive. Follow the firmware project's own instructions, and only flash a drive it lists as supported.

### Dumping with redumper

1. Download the latest [redumper release](https://github.com/superg/redumper/releases) and unpack it.
2. Insert the disc and run, with your drive letter:

```powershell
.\redumper.exe disc --drive=E: --retries=100 --image-name=mcla --image-path=dump
```

3. Wait for it to finish and check its output for read errors. `--retries=100` retries bad sectors; without it errors are only recorded. Existing output files are not replaced unless you add `--overwrite`.
4. Select the resulting `.iso` in the launcher with **Choose the disc image**.

If you get SCSI errors with an OmniDrive drive, redumper suggests a smaller transfer length (`--dump-read-size`).

### Other dumping programs

| Program | Notes |
|---|---|
| [MPF](https://github.com/SabreTools/MPF) | Front end that runs redumper, Aaru or DiscImageCreator. |
| [DiscImageCreator](https://github.com/saramibreak/DiscImageCreator/wiki) | With a Kreon drive: `DiscImageCreator.exe xbox E foo.iso 8`, where the last number is the drive speed. |

### Converting or extracting an image

The wizard needs none of this. These tools are for keeping a smaller copy or looking at the files:

- [XboxKit](https://github.com/Deterous/XboxKit) converts a Redump ISO into an XISO and the pieces needed to rebuild it: `.\xboxkit.exe -a game.iso`.
- [extract-xiso](https://github.com/XboxDev/extract-xiso) lists (`extract-xiso -l game.iso`) and extracts (`extract-xiso game.iso -d MCLA_Game_Files`) XISO images. Its README does not mention full Redump ISOs, so use it on an XISO.
- ConsoleMods has a page on [ISO extraction and repacking](https://consolemods.org/wiki/Xbox:ISO_Extraction_%26_Repacking).

## Modified Xbox 360

If you already own a console that runs homebrew (RGH or JTAG), its dashboard can copy the files of an inserted disc to a USB drive. Aurora and Freestyle Dash are two dashboards used for this; follow their documentation for the exact menus. 
1. Insert your disc in the console.
2. In the dashboard, copy the disc's contents to a USB drive. Copy everything, including subfolders.
3. Move that folder to your PC.
4. Check that the four files listed under [What LARecomp accepts](#what-larecomp-accepts) are directly inside it, not one folder deeper.

An Xbox One or Xbox Series console cannot be used to rip the disc.

This page does not cover how to modify a console.

A "Games on Demand" container or a game installed to the console's hard drive from the stock dashboard is a different format. The install wizard does not read it.

## Installing

Follow [Getting Started](Getting-Started) to install with the launcher. It checks that `default.xex` matches the supported disc and that the required files are present.

### If you built the game yourself

**From an ISO:** start LARecomp. When it finds no game data it opens the install wizard. Select the ISO and an install folder. If extraction fails, the wizard shows the error and lets you select an ISO again; an existing destination file is kept if its replacement fails. For an unattended install, set the `LARECOMP_INSTALL_ISO` environment variable to the ISO's path.

**From a folder:** name it `MCLA_Game_Files` and put it beside the executable, or start with `--game_data_root=<folder>`, or set the `MCLA_GAME_DATA` environment variable. The full lookup order is in [Getting Started](Getting-Started#game-data-folder).

## Checking your `default.xex`

The build describes the supported executable as 9,252,864 bytes with this SHA-256 (`cmake/InstallManifest.cmake`):

```
c386f4001fa569e6ad4b982f441f67412f00b3f47c166134555cd4b59854a432
```

To check yours:

```powershell
Get-FileHash .\MCLA_Game_Files\default.xex -Algorithm SHA256
```

The game's own ISO wizard checks the title ID. The launcher also checks the exact version of `default.xex`.

## Failure modes

These messages come from the game’s own wizard. For the launcher, see [Troubleshooting](Troubleshooting#installing-the-launcher-and-game).

| Message or symptom | Meaning |
|---|---|
| `The selected file is not a recognized Xbox 360 game ISO.` | The image has no Xbox 360 game filesystem. Usually it was made with a drive that only saw the video partition. |
| `The ISO does not contain default.xex.` | The filesystem was read but it is not a complete game disc. |
| `The selected ISO is not MCLA: CE. Found Title ID: ...` | The ISO belongs to another game. |
| `Installation completed, but game files are missing from the install directory` | One of the required files is absent. The log names it. Dump the disc again. |
| The wizard opens although you copied the files | The folder is incomplete or is not in a place LARecomp looks. See [Getting Started](Getting-Started#game-data-folder). |

## Not documented in the source

- A tested list of drives, and how to install Kreon or OmniDrive step by step. The drive notes above come from the linked third-party pages and were not tried for this wiki.
- How long a dump takes and how large the image is.
- The menus of the console dashboards.
- Other regional releases and other versions of the disc.

## Related

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
