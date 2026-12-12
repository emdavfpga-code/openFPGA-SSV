# Building the Pocket SSV cores

The Quartus project targets the Analogue Pocket Cyclone V 5CEBA4F23C8 and uses the revision `ap_core`. The release builds used Quartus Prime Lite 23.1std.0 Build 991 with Cyclone V device support. The same bitstreams are used in the Arcade entries and in the nine-game launcher.

| `-Game` | Games using this build | v0.2.2 bitstream SHA-256 |
| --- | --- | --- |
| `dynagear` | Dyna Gear | `7fe745d2de35f9b2f68d2a8104c4ad2584320c52449c1b1f6980a5c3f0b990cf` |
| `vasara` | Vasara and Vasara 2 | `539ecbbc618b2c13a87c662384bff2ebae9dabd7d6627cce2fd0791e1edf6f0e` |
| `mslider` | Monster Slider | `8aa23235f1023c2e69ad51f3f04416ec318b4b00e7cede6453bad2f857a6266f` |
| `ultrax` | Ultra X Weapons | `7201b908316e148d571d6b40cac9a31cf720cd89577fc411f4bbae56067e8cd7` |
| `cairblad` | Change Air Blade | `2ee2dfdbe4721151206e6709f5e02ee6cb674816438348ec10b6e550eac24c47` |
| `drifto94` | Drift Out '94 | `51b79ad6a8423bcf1e90454fd6f700c19fdb779bda243d5c57869ca5f860f2d1` |
| `stmblade` | Storm Blade | `d7e9f3688aaac2fbac5db9abdee82b9d5adc1eb50a9f6e96a74a884eb4588ec9` |
| `twineag2` | Twin Eagle II | `fb28c232d35a2620084ab93547d8a4f2ef5ce3b0873ce64a1352be4af2502a4d` |

Download and extract [the corresponding source archive](https://github.com/emdavfpga-code/openFPGA-SSV/releases/download/v0.2.2/EmDav-SSV-Source-v0.2.2.zip). Paths below are relative to its extracted source tree.

## Build

`fpga` holds the shared project. `games/<game>` holds the files that differ for that game's release build, including its `ap_core.qsf` with the game's macro. Together they are the exact source each published bitstream was built from.

In PowerShell with Quartus on your PATH, run this from the source directory with the game you want.

```powershell
.\Build-Pocket.ps1 -Game vasara
```

On Windows, `-QuartusBin` can point to your installation's `quartus/bin64` directory. The script copies the shared and game files to `build/<game>`, runs map, fit and assembly, converts the RBF to Pocket bit order, then requests a static timing report. The converted file is `output_files/bitstream.rbf_r` in that folder. The APF pre-flow hook records build time when invoked, so a clean rebuild can produce a different binary hash. Verify a changed build on hardware.

## Timing and size

Every build meets timing at all corners. Slack is the worst value across the four timing models.

| Build | Worst setup slack | Worst hold slack | ALMs of 18,480 | M10K blocks of 308 |
| --- | --- | --- | --- | --- |
| `dynagear` | +0.741 ns | +0.078 ns | 11,699 | 280 |
| `vasara` | +0.483 ns | +0.115 ns | 11,887 | 280 |
| `mslider` | +0.419 ns | +0.114 ns | 11,760 | 280 |
| `ultrax` | +0.784 ns | +0.075 ns | 11,755 | 280 |
| `cairblad` | +0.563 ns | +0.070 ns | 11,835 | 282 |
| `drifto94` | +0.724 ns | +0.027 ns | 12,534 | 290 |
| `stmblade` | +0.635 ns | +0.076 ns | 12,416 | 290 |
| `twineag2` | +0.706 ns | +0.104 ns | 12,393 | 288 |

The system clock is 48.32 MHz and the SDRAM clock 96.63 MHz.

## Port changes

- **CPU.** The MiSTer core's V60 is replaced by mmnbass's smaller microcoded V60. The microcode adds instructions these games need that the System 32 games did not: PREPARE, DISPOSE, MULX, DIVUX with a register divisor, and MOVD. One operand-size correction covers UPDPSW.H.
- **Memory.** Graphics, samples and program run from the Pocket's SDRAM. The 256 KB sprite RAM also moved there, behind a cache (`core/ssv_spr_cache.sv`) that pauses the renderers on a miss.
- **Protection chip.** Drift Out '94, Storm Blade and Twin Eagle II include the ST010. Its program is read from your own game image at load time; nothing from the chip is in the bitstream or this source.
- **Pocket side.** `core/core_top.sv`, `core/rom_loader.sv`, `core/video_out.sv`, `core/audio_out.sv` and `core/nvram_save.sv` handle the APF data slots, loading, video, audio, menu switches and save files.

## CPU microcode

The three `v2_*.hex` files in `core/v60v2` are generated. With Python 3, from the `microcode` directory:

```powershell
python build_microcode.py system32/M1-functional/m1_m11_microcode.py out ext
```

| Option | Builds |
| --- | --- |
| none | `dynagear`, `vasara` |
| `ext` | `mslider`, `ultrax`, `stmblade`, `twineag2` |
| `divux` | `cairblad` |
| `movd` | `drifto94` |

Copy `m1_cstore.hex`, `m1_dispatch.hex` and `m1_mode.hex` over the matching `v2_` files. All four options reproduce the files used in the release builds.

## Dependencies and notices

- The SSV board is meathax/meatsauce, `cores/SVV`, at commit `00383ea96e0ba72af8039b32b895a952eec2d832`, GPL-3.0. Upstream README and credits · License
- The compact V60 and its microcode generator are from mmnbass/openfpga-System32 at commit `abf462f0ef50ef2481ea66e1a7c969cf1fc6d034`, GPL-3.0-or-later. Upstream notices
- Analogue's Pocket Framework is under `fpga/apf`. Its license notice appears at the start of `apf_top.v`. APF notice · [Referenced Pocket EULA](https://www.analogue.link/pocket-eula)
- Intel/Altera notices accompany the Quartus project and the generated PLL and I/O blocks. Install the matching Quartus tools and device libraries to rebuild these components. Quartus project notice
- Source files retain their authorship and license notices. The Pocket changes are by EmDav, December 2026, under GPL-3.0.
