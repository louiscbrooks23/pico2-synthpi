<!-- SPDX-License-Identifier: CERN-OHL-S-2.0 -->
<!-- Copyright (C) 2026 Louis Brooks -->

# pico2-synthpi
![DSP board](hardware/images/dsp_board_top.png)

This repository provides hardware designs for a general-purpose Raspberry Pi Pico 2 development board for audio projects.

The idea behind this project was to design a development board for the Pi Pico 2 (RP2350) for developing digital synthesizers and other audio projects.

I tested this project by building a small toy synthesizer and MIDI music player for some family members for Christmas 2026. I have not included the code here, but in these days of LLMs, this repo as a source should allow for a multitude of project possibilities with this hardware. [`hardware/README.md`](hardware/README.md) documents the pin map, signal paths and firmware notes in detail for that purpose.

The control board provided with the project does not use all functions of the DSP board (for example SPI), but it demonstrates the use of an MCP23008 8-bit I²C I/O expander to provide additional GPIO. If required, an ADS1115 or similar could be added on the I²C bus to provide additional ADC inputs (I did not need it).

Features of this hardware design:

- Support for the Raspberry Pi Pico 2 microcontroller board.

- ES8388 audio codec: it provides great value for a device like this, costing around $1 and providing "good enough" audio quality. It would not be suitable for professional audio applications, but for toys and experiments it is fine :)

- Stereo line in, line out and headphone output.

- MIDI in and out on 3.5 mm TRS jacks (Type A). The Pico 2 also supports MIDI over its USB port; these jacks provide separate connectivity. For my project I powered the device from an Android phone, which I also used as a MIDI controller.

- Gate and clock inputs, buffered and sent to Pico 2 GPIO (active low at the GPIO).

- FRAM: I used a 64 Kbit (8 KB) device; larger devices of the same family use the same pinout. Great for saving persistent settings across restarts.

- microSD card: bulk storage. I used it for storing MIDI files and recordings.

Further hardware information is available in [`hardware/README.md`](hardware/README.md).

## Repository layout

| Folder | Contents | Licence |
|---|---|---|
| [`hardware/`](hardware/) | Schematic, PCB, BOM and assembly files for the DSP board and control board (v0.2), and the hardware documentation | CERN-OHL-S-2.0 |

## Status and to-do
- The hardware has been tested on the prototype boards; test code is not provided. One fix in these design files, the microSD card-detect pull-up (R35), was added after the prototypes were built (see the known issues in the hardware README).
- Almost all components on the DSP board were assembled with JLCPCB PCBA. I ended up soldering a few components myself that were easy and would have cost a few dollars more with PCBA (jacks, electrolytic capacitors and the ferrite bead). The control board was entirely hand-soldered, mostly with through-hole parts; the only tricky part was the MCP23008, but with enough flux it was fine.
- I made a mistake with the buttons on the control board: the button footprint is for the Kailh CPG135001D01, a low-profile (Choc v1) key switch. It is worth changing the footprint to standard key switches if you build it, since these switches are not always easy to get.
- Known issues and ideas for the next revision are listed in [`hardware/README.md`, section 12](hardware/README.md#12-known-issues-in-this-revision).

## Licence and credits

Copyright (C) 2026 Louis Brooks.

The hardware files in this repository (`hardware/`: schematic, PCB, BOM, placement files and the hardware documentation) are released under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal** (`CERN-OHL-S-2.0`). The standard notice, including the requirement to keep the source location with any product you make from this design, is in [`hardware/README.md`](hardware/README.md#15-licence-and-credits).
