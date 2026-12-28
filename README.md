# NeoSNES Pocket test builds

Test builds of NeoSNES, a Super Nintendo core for the Analogue Pocket with CRT looks and video filters. They are for trying things out and may break. Back up your saves first.

Download them from the [Releases](../../releases) page.

## Latest build

**[Test 1](../../releases/tag/0.1.0-test.1)** is for the Pocket's own screen and the Dock. Automatic switching on the Dock is new and needs testing.

* `Tube` draws the picture like a CRT, with scanlines that get thicker in bright areas
* `Cleanup` has dedithering and smoothing, and `Signal` has S-Video and composite. They can be used together
* `Layer Lens` shows only some of a game's layers
* `Low Health Effects` reacts to your health in Super Metroid, Zelda: A Link to the Past, and Mega Man X

It doesn't run Super FX games yet. Use [Tube 2](../../releases/tag/0.1.0-tube.2) for those.

## How builds are named

`Test 1`, `Test 2`, and so on. The number goes up with every build and is never reused.

* All test builds are one core, `alfatreze.NeoSNES_Test`. A newer build replaces the older one, and other SNES cores stay as they are.
* The Pocket shows the full version, such as `0.1.0-test.1`. The first part is the NeoSNES version the test is meant for.
* Tube and Effects were separate tests before Test 1. Their old builds are still on the Releases page.

## Installation

1. Unzip the release and copy the contents of its `Cores` and `Platforms` folders into the same folders on your SD card.
2. Put your ROMs in `/Assets/snes/common`, the same folder other SNES cores use.

Test builds are in the Pocket menu under `NeoSNES Test`.

All SNES cores on the card share the same ROMs and save files. To remove the test core, delete `alfatreze.NeoSNES_Test` from `Cores`.

## Reporting a problem

Open an [issue](../../issues) here with the build, the game, your settings, and whether you were docked. Please don't report these builds to agg23 or srg320.

## Credits and license

Based on [agg23's SNES core](https://github.com/agg23/openfpga-SNES), a port of the [MiSTer core](https://github.com/MiSTer-devel/SNES_MiSTer) by [srg320](https://github.com/srg320). Savestates and Sleep are the work of Timothy Redaelli ([#113](https://github.com/agg23/openfpga-SNES/pull/113)).

GPL-3.0. Every release includes the source it was built from. Not affiliated with Analogue or Nintendo.
