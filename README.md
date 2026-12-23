# Sammy Seta Visco (SSV) for Analogue Pocket

**v0.2.2 · Pocket port by EmDav**

Nine games on the Sammy / Seta / Visco (SSV) arcade hardware, played on a physical Analogue Pocket. Each game has its own entry under **Arcade**, and all nine are also available from one launcher under **Arcade Multi → Sammy Seta Visco (SSV)**.

| Dyna Gear | Drift Out '94 | Twin Eagle II |
| --- | --- | --- |
| ![Dyna Gear](docs/images/dynagear.png) | ![Drift Out '94](docs/images/drifto94.png) | ![Twin Eagle II](docs/images/twineag2.png) |

| Ultra X Weapons | Storm Blade | Monster Slider |
| --- | --- | --- |
| ![Ultra X Weapons](docs/images/ultrax.png) | ![Storm Blade](docs/images/stmblade.png) | ![Monster Slider](docs/images/mslider.png) |

| Change Air Blade | Vasara | Vasara 2 |
| --- | --- | --- |
| ![Change Air Blade](docs/images/cairblad.png) | ![Vasara](docs/images/vasara.png) | ![Vasara 2](docs/images/vasara2.png) |

![Nine-game launcher](docs/images/ssv.png)

## What's in v0.2.2

- **First public release**, with nine games: Dyna Gear, Drift Out '94, Twin Eagle II, Ultra X Weapons, Storm Blade, Monster Slider, Change Air Blade, Vasara and Vasara 2.
- **Nine-game launcher** under Arcade Multi. Each game also keeps its own entry under Arcade.
- **Timing met.** All eight FPGA builds pass every setup and hold check in Quartus.
- **Cabinet switches in the menu.** Difficulty, coinage, demo sounds and each game's other switches are in Core Settings and are remembered.
- **Save files** for Change Air Blade and Drift Out '94, the two games that use the board's battery-backed memory.

## Pocket screenshots

| Dyna Gear | Drift Out '94 | Twin Eagle II |
| --- | --- | --- |
| ![Dyna Gear title](docs/screenshots/20261212_164953.png) | ![Drift Out '94 title](docs/screenshots/20261212_164841.png) | ![Twin Eagle II title](docs/screenshots/20261212_165611.png) |
| ![Dyna Gear gameplay](docs/screenshots/20261212_165024.png) |  | ![Twin Eagle II gameplay](docs/screenshots/20261212_165623.png) |

| Ultra X Weapons | Storm Blade | Monster Slider |
| --- | --- | --- |
| ![Ultra X Weapons title](docs/screenshots/20261212_165741.png) | ![Storm Blade title](docs/screenshots/20261212_165237.png) | ![Monster Slider round start](docs/screenshots/20261212_165138.png) |
| ![Ultra X Weapons gameplay](docs/screenshots/20261212_165845.png) | ![Storm Blade gameplay](docs/screenshots/20261212_165354.png) |  |

| Change Air Blade | Vasara | Vasara 2 |
| --- | --- | --- |
| ![Change Air Blade title](docs/screenshots/20261212_180032.png) | ![Vasara title](docs/screenshots/20261212_165951.png) | ![Vasara 2 title](docs/screenshots/20261212_170145.png) |
| ![Change Air Blade gameplay](docs/screenshots/20261212_180133.png) | ![Vasara gameplay](docs/screenshots/20261212_170034.png) | ![Vasara 2 gameplay](docs/screenshots/20261212_170214.png) |

## Install

1. Download **EmDav-SSV-Pocket-v0.2.2.zip** from [Releases](https://github.com/emdavfpga-code/openFPGA-SSV/releases) and extract it on your computer.
2. Merge the **Cores**, **Platforms**, **Assets** and **Presets** folders into the root of your Pocket microSD. Keep **Tools/SSV** on your computer. Pocket OS 1.1 or later is required.
3. Build the game images from your own MAME ROM sets with the included packer (below) and copy them to the folders in the table. The release contains no game ROMs or prepacked images.
4. Eject the card safely, start the Pocket, and open **openFPGA → Arcade** or **Arcade Multi → Sammy Seta Visco (SSV)**. Press **Select** to insert a credit, then **Start**.

## Games and ROM filenames

| Game | MAME set and `-Game` | Arcade entry image | Size in bytes |
| --- | --- | --- | --- |
| Dyna Gear (1993) | `dynagear` | `Assets/dynagear/common/dynagear.rom` | 22,020,096 |
| Drift Out '94 (1994) | `drifto94` | `Assets/drifto94/common/drifto94.rom` | 46,206,976 |
| Twin Eagle II (1994) | `twineag2` | `Assets/twineag2/common/twineag2.rom` | 35,721,216 |
| Ultra X Weapons (1995) | `ultrax` | `Assets/ultrax/common/ultrax.rom` | 23,068,672 |
| Storm Blade (1996) | `stmblade` | `Assets/stmblade/common/stmblade.rom` | 33,624,064 |
| Monster Slider (1997) | `mslider` | `Assets/mslider/common/mslider.rom` | 15,728,640 |
| Change Air Blade (1999) | `cairblad` | `Assets/cairblad/common/cairblad.rom` | 39,845,888 |
| Vasara (2000) | `vasara` | `Assets/vasara/common/vasara.rom` | 46,137,344 |
| Vasara 2 (2001) | `vasara2` | `Assets/vasara2/common/vasara2.rom` | 46,137,344 |

For the nine-game launcher, put the same images together in `Assets/ssv/common/`.

Drift Out '94, Storm Blade and Twin Eagle II also need the `st010.bin` chip dump. Some MAME collections keep it inside the game's set, others in a separate `st010.zip`. The packer identifies each chip by size and CRC32, lists anything missing, and checks the finished image against the one used for testing before it writes it. Full chip names and checksums are in `Tools/SSV/ssv_sets.json`.

## Pack a game on Windows

Open PowerShell in the extracted release folder and substitute your own path:

```powershell
& .\Tools\SSV\Pack-Ssv.ps1 -Game vasara -Source C:\Roms\vasara.zip -OutputFile .\vasara.rom
```

Use the `-Game` value from the table for the other games. If the chips are spread over more than one archive, list them all:

```powershell
$archives = @('C:\Roms\stmblade.zip', 'C:\Roms\st010.zip')
& .\Tools\SSV\Pack-Ssv.ps1 -Game stmblade -Source $archives -OutputFile .\stmblade.rom
```

If Windows blocks the script, run `Set-ExecutionPolicy -Scope Process Bypass` in that window first.

## Controls

| Pocket | Dyna Gear | Vasara, Vasara 2 | Change Air Blade | Monster Slider | Other games |
| --- | --- | --- | --- | --- | --- |
| D-pad | Move | Move | Move | Move | Move / steer |
| B | Attack | Shot | Shot | Rotate left | Button 1 |
| A | Jump | Special | Bomb | Rotate right | Button 2 |
| Y | Not used | Rapid fire | Option | Tilt | Button 3 |
| Select / Start | Insert credit / start | Insert credit / start | Insert credit / start | Insert credit / start | Insert credit / start |

Buttons can be remapped in the Pocket's controls menu.

**Game test menu:** open **Core Settings → Service Mode**, choose **On**, then use **Reset Game**. Set it back to **Off** and reset again to play.

## Known issues

- **High scores are saved only in Change Air Blade and Drift Out '94.** The save files are written on the test Pocket, but scores surviving a full power-off have not been checked separately. The other games start with their default scores each time.
- **Storm Blade keeps no scores or settings of its own.** This is normal: the game never uses the board's save memory, and MAME behaves the same way. The Pocket still creates an empty save file for it. Switches set in Core Settings are remembered.
- **Sleep is not supported.**
- **Test coverage is limited to one Pocket.** Every game has been played, but full completion, two-player play on the Dock and long sessions have not been certified.

## Troubleshooting

- **Missing chips.** Use the exact MAME set in the table; clones and older dumps have different chips. Compare with `ssv_sets.json`.
- **The game does not appear or does not load.** Check the assets folder, filename and exact size.
- **Reporting a problem.** Include the Pocket OS version, game, release version, which launcher you used, and where the problem happens. A screenshot helps.

## Source and credits

Each release includes **EmDav-SSV-Source-v0.2.2.zip** with the Quartus project, every game's build files, the CPU microcode tools, the build script and notices, and **SHA256SUMS.txt**. [Quartus build guide](docs/BUILD.md)

Pocket port and hardware testing by **EmDav**. The SSV board comes from [meathax's Sammy Seta Visco MiSTer core](https://github.com/meathax/meatsauce/tree/00383ea96e0ba72af8039b32b895a952eec2d832). The compact V60 CPU comes from [mmnbass's Sega System 32 Pocket core](https://github.com/mmnbass/openfpga-System32/tree/abf462f0ef50ef2481ea66e1a7c969cf1fc6d034). Both projects credit [MAME](https://github.com/mamedev/mame) as their behavioral reference, and the ROM set definitions follow MAME. Licensed under GPL-3.0; third-party notices are in the source archive. The arcade games and their artwork belong to their respective rights holders.

## Support

This core is free and always will be. If you'd like to support my Pocket porting work, you can [buy me a coffee](https://buymeacoffee.com/emdavfpgav).

<a href="https://buymeacoffee.com/emdavfpgav"><img src="https://raw.githubusercontent.com/emdavfpga-code/openFPGA-Battletoads/1a2ee0d9f5565688d263b91995d32ef1c2679331/docs/images/buy-me-a-coffee-qr.png" alt="Buy Me a Coffee QR code" width="180"></a>
