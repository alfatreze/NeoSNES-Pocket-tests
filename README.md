# NeoSNES Pocket test builds

Test builds of NeoSNES, a Super Nintendo core for the Analogue Pocket with CRT looks and video filters. They are for trying things out and may break. Back up your saves first.

Download them from the [Releases](../../releases) page.

## Tests

| Test | What it is | Latest | Status |
| --- | --- | --- | --- |
| Tube | Draws the picture like a CRT, with scanlines that get thicker in bright areas | [Tube 1](../../releases/tag/0.1.0-tube.1) | Works on the Pocket, garbled on the Dock |

## How builds are named

`Tube 1`, `Tube 2`, and so on: the topic, then a number that goes up with every build. Numbers are never reused.

* Each topic is its own core, such as `alfatreze.NeoSNES_Tube`. A newer build replaces the older one, and other topics and SNES cores stay as they are.
* The Pocket shows the full version, such as `0.1.0-tube.1`. The first part is the NeoSNES version the test is meant for.
* When a test is finished, it moves into NeoSNES and its core can be deleted from the card.

## Installation

1. Unzip the release and copy the core folder, such as `alfatreze.NeoSNES_Tube`, into the `Cores` folder on your SD card.
2. The SNES platform files must be on the card. If you have [agg23's SNES core](https://github.com/agg23/openfpga-SNES) installed, they already are.
3. Put your ROMs in `/Assets/snes/common`.

All SNES cores on the card share the same ROMs and save files. To remove a test, delete its folder from `Cores`.

## Reporting a problem

Open an [issue](../../issues) here with the build, the game, your settings, and whether you were docked. Please don't report these builds to agg23 or srg320.

## Credits and license

Based on [agg23's SNES core](https://github.com/agg23/openfpga-SNES), a port of the [MiSTer core](https://github.com/MiSTer-devel/SNES_MiSTer) by [srg320](https://github.com/srg320). Savestates and Sleep are the work of Timothy Redaelli ([#113](https://github.com/agg23/openfpga-SNES/pull/113)).

GPL-3.0. Every release includes the source it was built from. Not affiliated with Analogue or Nintendo.
