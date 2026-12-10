<!-- SPDX-License-Identifier: CERN-OHL-S-2.0 -->
<!-- Copyright (C) 2026 Louis Brooks -->

# pico2-synthpi hardware

Hardware design files and documentation for **SynthPi** (`LB-SYNTH-PI`): a two-board, Raspberry Pi Pico 2 (RP2350) based audio development platform with an ES8388 codec, MIDI in and out, gate and clock inputs, a microSD card and FRAM. The firmware is not published; this document is meant to give you everything needed to write your own.

It is written for two audiences: people who want to build or modify the boards, and developers or AI agents who need exact signal paths, pin maps and electrical limits to write firmware. Every number below is traced to one of these sources, tagged where it matters:

| Tag | Source |
|---|---|
| **(S)** | Schematic PDFs in `schematic/` |
| **(N)** | Netlist in the Gerber packages (`FlyingProbeTesting.json` inside `gerber/*.zip`), which is what the boards were made from |
| **(P)** | Gerbers, PCB PDFs in `pcb/` and renders in `images/` |
| **(C)** | Pick-and-place lists in `cpl/` and BOMs in `bom/` |
| **(D)** | Manufacturer datasheet |
| **(calc)** | Calculated here from component values, **not measured on a built board** |

Section 12 lists the known issues of this revision, including the one change not yet built. Read it before trusting a number.

## Contents

1. [At a glance](#1-at-a-glance)
2. [Files in this folder](#2-files-in-this-folder)
3. [Architecture and block diagram](#3-architecture-and-block-diagram)
4. [Mechanical: the two-board stack](#4-mechanical-the-two-board-stack)
5. [Power](#5-power)
6. [MCU pin map](#6-mcu-pin-map)
7. [Audio path](#7-audio-path)
8. [MIDI, gate and clock](#8-midi-gate-and-clock)
9. [Storage: microSD and FRAM](#9-storage-microsd-and-fram)
10. [Control board and headers](#10-control-board-and-headers)
11. [Notes for firmware](#11-notes-for-firmware)
12. [Known issues in this revision](#12-known-issues-in-this-revision)
13. [Bring-up checklist and test points](#13-bring-up-checklist-and-test-points)
14. [Parts and manufacturing](#14-parts-and-manufacturing)
15. [Licence and credits](#15-licence-and-credits)

---

## 1. At a glance

| Item | Value |
|---|---|
| Project name in schematic title block | `SynthPi` (`/dev/dsp`) |
| Revision | **v0.2**: schematic title blocks **(S)** and DSP board silkscreen (`LB-SYNTH-PI v0.2`) **(P)** |
| DSP board | Pico 2, ES8388 codec, audio/MIDI/gate/clock jacks, microSD, FRAM, power |
| Control board | 3 pots, rotary encoder with push switch, 6 key switches (via an MCP23008 I/O expander), 0.96 in OLED |
| EDA tool | EasyEDA Pro (`pico2_synthpi.epro2`) |
| Board outline | **85 x 85 mm** each, four 1.6 mm plated corner holes in matching positions **(P)** |
| Copper layers | **Four** on both boards, inner layers solid GND pours **(P)** |
| MCU | Raspberry Pi Pico 2 module (RP2350), soldered as an SMD module (U8) |
| Audio codec | Everest ES8388 (U1), I²C control at **0x10**, I²S data, MCLK from the Pico |
| Audio I/O | Stereo line in, stereo line out, stereo headphone out, all 3.5 mm TRS |
| MIDI | In (6N137 optocoupler) and out, both on 3.5 mm **TRS Type A** jacks |
| Gate and clock | 2 inputs on 3.5 mm jacks, NPN buffered, each with an LED |
| Storage | microSD (SPI0) and 64 Kbit I²C FRAM (MB85RC64TA, 0x50) |
| Power input | **USB on the Pico 2 module only** (VBUS); on-board 5 V current limiter, 3.3 V analog LDO, power slide switch |
| Parts count | DSP board 123 placed items (105 SMD), control board 26 (8 SMD) **(C)** |

---

## 2. Files in this folder

```
hardware/
├── README.md                          this file
├── LICENSE                            CERN-OHL-S v2
├── pico2_synthpi.epro2                EasyEDA Pro project (both boards)
├── schematic/
│   ├── dsp_board_schematic.pdf        4 pages
│   └── control_board_schematic.pdf    1 page
├── pcb/
│   ├── dsp_board.pdf                  layer views, DSP board
│   └── control_board.pdf              layer views, control board
├── bom/                               BOMs grouped by part, with LCSC numbers (UTF-16, tab-separated, EasyEDA export)
│   ├── dsp_board_bom.csv
│   └── control_board_bom.csv
├── cpl/                               pick-and-place lists (JLCPCB columns), .csv and .xlsx
│   ├── dsp_board_cpl.csv / .xlsx
│   └── control_board_cpl.csv / .xlsx
├── gerber/                            Gerber, drill and flying-probe netlist files, ready to upload to JLCPCB
│   ├── dsp_board.zip
│   └── control_board.zip
└── images/                            PCB renders and schematic page images
```

The BOMs and CPLs were checked against the netlist: every placed designator appears in exactly one BOM line and one CPL row, with none missing or extra (DSP: 45 BOM lines, 123 parts; control: 11 lines, 26 parts) **(C, N)**.

### Schematic page map

| PDF page | Title-block page | Content | Image |
|---|---|---|---|
| DSP 1 | P1 | Pico 2, microSD, FRAM, SPI0/I²C/GPIO headers, pot inputs, reset, SWD | [`images/sch_dsp_1_mcu_storage_headers.png`](images/sch_dsp_1_mcu_storage_headers.png) |
| DSP 2 | P3 | ES8388 codec, line in, line out, headphone out, test points | [`images/sch_dsp_2_codec_audio.png`](images/sch_dsp_2_codec_audio.png) |
| DSP 3 | P2 | Power: TPS25200 current limiter, LP2985 analog LDO, power switch, power headers | [`images/sch_dsp_3_power.png`](images/sch_dsp_3_power.png) |
| DSP 4 | P4 | MIDI in and out, gate and clock inputs | [`images/sch_dsp_4_midi_gate_clock.png`](images/sch_dsp_4_midi_gate_clock.png) |
| Control 1 | P1 | MCP23008 and switches, pots, encoder, OLED, headers | [`images/sch_control_board.png`](images/sch_control_board.png) |

(The "Page" field in the DSP title blocks does not follow the PDF order: the codec page is P3 and the power page P2.)

### PCB renders

| Image | What it shows |
|---|---|
| [`images/dsp_board_top.png`](images/dsp_board_top.png) | DSP board, top copper and silkscreen (all parts are on this side) |
| [`images/dsp_board_bottom.png`](images/dsp_board_bottom.png) | DSP board underside |
| [`images/dsp_board_3d.png`](images/dsp_board_3d.png) | DSP board, 3D render |
| [`images/control_board_top.png`](images/control_board_top.png) | Control board, panel side (pots, encoder, switches, OLED) |
| [`images/control_board_bottom.png`](images/control_board_bottom.png) | Control board underside: header pins, MCP23008, pin-name silkscreen |
| [`images/control_board_3d.png`](images/control_board_3d.png) | Control board, 3D render |

![DSP board 3D](images/dsp_board_3d.png)
![Control board 3D](images/control_board_3d.png)

---

## 3. Architecture and block diagram

```mermaid
flowchart LR
  subgraph CTRL["Control board"]
    POTS["3 pots (10k)<br/>+3V_A to GND"]
    ENC["Encoder A/B/SW"]
    KEYS["6 key switches"]
    MCP["MCP23008<br/>I2C 0x20"]
    OLED["OLED 128x64<br/>I2C 0x3C"]
    KEYS --> MCP
  end
  subgraph DSP["DSP board (LB-SYNTH-PI)"]
    PICO["Pico 2 (RP2350)"]
    CODEC["ES8388 codec<br/>I2C 0x10, I2S"]
    FRAM["FRAM MB85RC64TA<br/>I2C 0x50"]
    SD["microSD (SPI0)"]
    MIDI["MIDI in (6N137)<br/>MIDI out (NPN)"]
    GC["Gate / clock in<br/>NPN, inverting"]
    PWR["VBUS -> TPS25200 -> +5V<br/>LP2985 -> +3V_A"]
  end
  J_IN["Line in jack"] --> CODEC
  CODEC --> J_OUT["Line out jack"]
  CODEC --> J_HP["Headphone jack"]
  PICO <-- "I2S GP10-13, MCLK GP21" --> CODEC
  PICO -- "I2C0 GP4/GP5" --> CODEC
  PICO -- "I2C0" --> FRAM
  PICO -- "I2C0 (header)" --> MCP
  PICO -- "I2C0 (header)" --> OLED
  MCP -- "INT -> GP6" --> PICO
  ENC -- "GP7, GP8, GP9" --> PICO
  POTS -- "GP26, GP27, GP28" --> PICO
  PICO <-- "SPI0 GP16-19, CS GP22" --> SD
  PICO <-- "UART0 GP0/GP1" --> MIDI
  GC -- "GP14, GP15" --> PICO
  PWR --> DSP
```

Key architectural facts:

* **Two PCBs, one stack.** The control board carries the user interface; everything else, including all jacks, is on the DSP board. They join through eight header pairs ([section 10](#10-control-board-and-headers)).
* **One I²C bus does almost everything.** `I2C0` (GP4/GP5) carries the codec, the FRAM, the MCP23008 and the OLED. `I2C1` (GP2/GP3) is only brought out to a header.
* **One SPI bus** (SPI0) serves the microSD card and an 8-pin expansion header, each with its own chip select.
* **Two 3.3 V rails.** `+3V3_D` is the Pico's own regulator output; `+3V_A` is a separate LP2985 LDO for the codec analog supply, the headphone driver, the pots and the Pico ADC reference.
* **One ground net** on both boards, with solid ground pours on both inner layers **(N, P)**.
* **USB powered.** The only power input is the Pico 2's USB connector. The board has no VSYS input and no other supply connector.

---

## 4. Mechanical: the two-board stack

The control board sits on top of the DSP board, panel side up:

```
   pots, encoder, key switches, OLED     (control board top side = panel side)
   ===================================== control board
   MCP23008, R1/R2, male header pins     (control board bottom side)
   female header sockets                 (DSP board top side)
   Pico 2, codec, jacks, SD card, ...    (DSP board top side)
   ===================================== DSP board
```

* All DSP board parts are on the **top** side **(C)**. The bottom carries only a small silkscreen picture.
* Control board parts: pots, encoder, OLED and switches on the **top**; the header pins, MCP23008, C1 to C5, R1 and R2 on the **bottom** **(C)**.
* Both boards are 85 x 85 mm and use the same coordinate frame, so the headers line up directly. Comparing the two netlists by pin position, every control board header pin lands on a DSP board pin of the same net **(N)**:

| Control board header | DSP board header | Centre X, Y (mm) | Position match |
|---|---|---|---|
| `3v3_D` | `3v3_D` | 11.23, -23.52 | exact |
| `I2C0` | `I2C0` | 12.45, -18.95 | within 0.03 mm (pin order reversed, nets match) |
| `GPIO1` | `GPIO1` | 4.06, -32.64 | **0.2 mm offset in Y** (works, see section 12) |
| `A1` | `A1` | 80.39, -52.32 | within 0.03 mm |
| `A2` | `A2` | 80.39, -60.07 | within 0.04 mm |
| `A3` | `A3` | 80.39, -67.18 | within 0.06 mm |
| `A_V1` | `A_V` | 78.87, -77.47 | within 0.06 mm |

* The DSP board's `D_V`, `I2C1`, `SPI0` and `PRG1` headers have no counterpart on the control board and stay accessible from the side.
* **Corner holes:** four 1.6 mm plated holes with 4.5 mm pads, tied to GND, at (2.87, -2.79), (82.25, -2.79), (2.90, -82.19) and (82.25, -82.19) mm on both boards **(P, N)**. 1.6 mm is too small for M2 or M3 screws; see section 12.
* Stack height is set by the female sockets on the DSP board and the 11.5 mm male pins on the control board; it is not stated in the files, so **measure before choosing spacers or an enclosure**.
* Jack positions (DSP board, all on the board edges): MIDI Out and MIDI In on the top edge, Gate In and Clock In on the left edge, Line In, Line Out and Headphone Out on the bottom edge. The microSD socket is on the right edge, and the Pico 2's USB connector faces the top edge **(P)**.

---

## 5. Power

### 5.1 Power tree **(S, N)**

```
Pico 2 USB connector
 └─ VBUS (Pico pin 40) ──┬── D1 D5V0L1B2WS-7 TVS to GND, C1 and C2 100 nF
                         ├── Pico 2 internal: VBUS -> VSYS -> on-module buck -> 3V3(OUT) = +3V3_D
                         │                    (pin 37 3V3_EN switched by SW1)
                         └── U2 TPS25200 current limiter (EN = +3V3_EN, ILIM R3 100 kΩ)
                              └── L1 ferrite (600 Ω) ── +5V ──┬── U4 LP2985-33 ── +3V_A
                                                               ├── U6 6N137 (MIDI in)
                                                               └── D_V header (5 V out)
+3V3_D (Pico 3V3 OUT, pin 36): ES8388 DVDD/PVDD, FRAM, microSD, I²C pull-ups, MCP23008, OLED, LEDs, gate/clock pull-ups, MIDI out source
+3V_A  (LP2985-33):            ES8388 AVDD and HPVDD, Pico ADC_VREF (pin 35), the 3 pots
```

### 5.2 Rails

| Rail | Source | Used by | Notes |
|---|---|---|---|
| `VBUS` | Pico 2 USB | Pico 2, U2 input | Test point `TPVBUS`. D1 is a 5 V bidirectional TVS |
| `+3V3_D` | Pico 2 on-module buck, 3V3(OUT) pin 36 | All digital parts and the control board | Test point `TP3vDIG`. Raspberry Pi recommends keeping the 3V3(OUT) load under about 300 mA **(D)** |
| `+3V3_EN` | Pico pin 37 | U2 EN, SW1 | R1 300 kΩ pull-up to VBUS (the module has its own pull-up too) |
| `+5V` | U2 TPS25200 (C11 22 µF at its output), then L1 ferrite | LP2985, 6N137, `D_V` header | Current limit set by R3 100 kΩ: about 1 A, interpolated from the TPS25200 datasheet table **(calc)**. Red `FAULT` LED (via R2 1 kΩ from VBUS) lights when U2 reports a fault |
| `+3V_A` | U4 LP2985-33 (150 mA LDO), C30 1 µF in, C16 2.2 µF out, C36 10 nF bypass | ES8388 AVDD, HPVDD, pots, Pico ADC_VREF | Test point `TP3V_A`. Supplies the headphone driver as well, so headphone current counts against its 150 mA |

* **Power switch (SW1, MSK12C02):** one position ties `3V3_EN` to GND. That turns off the Pico's regulator (so `+3V3_D`) and, through U2's EN pin, the `+5V` and `+3V_A` rails. With USB connected and SW1 off, only VBUS is live.
* **Power LED:** `POWER` (green) from `+3V3_D` through R24 1 kΩ.
* **Supply choice:** any USB source works, including a phone's USB-C OTG port (used during development, also as a USB MIDI controller). A USB 2.0 host port provides 500 mA.

---

## 6. MCU pin map

The Pico 2 is soldered on the DSP board as U8. Pin numbers are the Pico 2 edge pins as drawn in the schematic **(S, N)**.

| Pico pin | GPIO | Net | Connects to |
|---|---|---|---|
| 1 | GP0 | `UART0TX` | MIDI out driver (R32 1 kΩ to Q1 base) |
| 2 | GP1 | `UART0RX` | MIDI in (6N137 output, R40 1 kΩ pull-up to +3V3_D) |
| 4 | GP2 | `I2C1_SDA` | `I2C1` header, R10 2.2 kΩ pull-up |
| 5 | GP3 | `I2C1_SCL` | `I2C1` header, R9 2.2 kΩ pull-up |
| 6 | GP4 | `I2C0_SDA` | ES8388, FRAM, `I2C0` header (control board), R14 2.2 kΩ pull-up |
| 7 | GP5 | `I2C0_SCL` | ES8388, FRAM, `I2C0` header, R8 2.2 kΩ pull-up |
| 9 | GP6 | `GPIO6` | `GPIO1` header pin 4; control board MCP23008 `INT` |
| 10 | GP7 | `GPIO7` | `GPIO1` header pin 5; control board encoder A |
| 11 | GP8 | `GPIO8` | `GPIO1` header pin 6; control board encoder B |
| 12 | GP9 | `GPIO9` | `GPIO1` header pin 7; control board encoder switch |
| 14 | GP10 | `I2S_BCLK` | ES8388 SCLK via R15 33 Ω, test point `TPBCLK1` |
| 15 | GP11 | `I2S_LRCK` | ES8388 LRCK via R22 33 Ω, test point `TPLCK1` |
| 16 | GP12 | `I2S_ADC_DATA` | ES8388 ASDOUT via R23 33 Ω (codec to MCU), test point `TPADC1` |
| 17 | GP13 | `I2S_DAC_DATA` | ES8388 DSDIN via R17 33 Ω (MCU to codec), test point `TPDAC1` |
| 19 | GP14 | `GATE_IN` | Gate input buffer (inverting, see 8.3) |
| 20 | GP15 | `CLK_IN` | Clock input buffer (inverting, see 8.3) |
| 21 | GP16 | `SPI_DOUT` | SPI0 RX (MISO): microSD DAT0 and `SPI0` header pin 6, R18 10 kΩ pull-up |
| 22 | GP17 | `SPI_CS` | `SPI0` header chip select via R4 33 Ω, R13 10 kΩ pull-up |
| 24 | GP18 | `SPI_CLK` | SPI0 SCK: microSD CLK; header via R6 33 Ω |
| 25 | GP19 | `SPI_DIN` | SPI0 TX (MOSI): microSD CMD; header via R5 33 Ω |
| 26 | GP20 | `SD_CD` | microSD card-detect switch, R35 10 kΩ pull-up |
| 27 | GP21 | `GPO_CLK` | ES8388 MCLK via R28 33 Ω (RP2350 clock output GPOUT0) |
| 29 | GP22 | `SD_SPI_CS` | microSD chip select (CD/DAT3), R19 10 kΩ pull-up |
| 30 | RUN | `RESET` | `RESET` button to GND |
| 31 | GP26 / ADC0 | `GPIO26` | Pot 1 (`A1` header) via R11 1 kΩ, C10 100 nF |
| 32 | GP27 / ADC1 | `GPIO27` | Pot 2 (`A2` header) via R12 1 kΩ, C9 100 nF |
| 34 | GP28 / ADC2 | `GPIO28` | Pot 3 (`A3` header) via R16 1 kΩ, C8 100 nF |
| 35 | ADC_VREF | `+3V_A` | Analog 3.3 V LDO, so the pots read ratiometrically |
| 36 | 3V3(OUT) | `+3V3_D` | Digital rail |
| 37 | 3V3_EN | `+3V3_EN` | Power switch SW1, U2 enable |
| 39 | VSYS | (no connection) | |
| 40 | VBUS | `VBUS` | Board power input |
| 3, 8, 13, 18, 23, 28, 33, 38, 42 | GND | `GND` | |
| 41, 43 | SWDIO, SWCLK | `PRG1` header | See 10.5 |

Notes:

* GP23 to GP25 and GP29 are internal to the Pico 2 module and not broken out. The module's six bottom test pads (TP1 to TP6) are not connected.
* There is no separate BOOTSEL button on the DSP board; use the one on the Pico 2 module, hold it while pressing `RESET`, or program over SWD.

---

## 7. Audio path

All on DSP schematic page 2 ([`images/sch_dsp_2_codec_audio.png`](images/sch_dsp_2_codec_audio.png)).

### 7.1 Codec **(S, N, D)**

| Item | Value |
|---|---|
| Part | Everest ES8388 (U1), QFN-28 4 x 4 mm with exposed pad to GND |
| Control | 2-wire (I²C). `CE` (pin 26) tied to GND, so the 7-bit address is **0x10** (datasheet: chip address 001000x, x = CE) |
| Interface | I²S slave; one LRCK pin (pin 7) shared by ADC and DAC; the Pico is the clock master |
| Clocks | MCLK from GP21 (RP2350 GPOUT0) via R28 33 Ω; SCLK from GP10; LRCK from GP11 |
| Supplies | DVDD and PVDD = `+3V3_D` (C3 10 µF, C17 100 nF); AVDD and HPVDD = `+3V_A` (C31 100 nF, C32 10 µF, C33 100 nF, C34 10 µF) |
| References | VREF (pin 10): C21 10 µF + C22 100 nF; ADCVREF (pin 19): C24 10 µF + C25 100 nF; VMID (pin 20): C26 10 µF + C27 100 nF |
| Inputs used | LIN1/RIN1 (pins 24, 23). LIN2/RIN2 (pins 22, 21) are not connected |
| Outputs used | LOUT1/ROUT1 (pins 12, 11) to line out; LOUT2/ROUT2 (pins 15, 14) to headphone out |
| Analog input impedance | 20 kΩ **(D)** |

### 7.2 Jack wiring

All audio and MIDI jacks are BOOMELE `PJ-307C` 3.5 mm stereo jacks. On every jack, pin 1 is the sleeve, pin 5 the tip and pin 2 the ring; pins 3 and 4 (switch contacts) are not connected. This mapping is inferred from the schematic (the left channel goes to pin 5 on every audio jack) and agrees with the MIDI wiring below **(S, N)**.

### 7.3 Line in **(S)**

```
tip  (L) ── R20 1 kΩ ── C18 1 µF ──┬── ES8388 LIN1 (pin 24)
                                   └── D4 BAT54S to GND and +3V_A
ring (R) ── R25 1 kΩ ── C19 1 µF ──┬── ES8388 RIN1 (pin 23)
                                   └── D3 BAT54S to GND and +3V_A
```

| Quantity | Value **(calc)** |
|---|---|
| Input impedance | About 21 kΩ (1 kΩ plus the codec's 20 kΩ) |
| High-pass | 1 / (2π x 21 kΩ x 1 µF) = **7.6 Hz** |
| Protection | BAT54S clamps at the codec pin to GND and `+3V_A`, with 1 kΩ series |
| Level | Set by the ES8388 input PGA in firmware; not measured |

### 7.4 Line out **(S)**

```
ES8388 LOUT1 (pin 12) ── C23 1 µF ── R27 10 Ω ── tip  (L)
ES8388 ROUT1 (pin 11) ── C20 1 µF ── R26 10 Ω ── ring (R)
```

High-pass 1 / (2π x 10 kΩ x 1 µF) = **16 Hz** into a 10 kΩ load, 3.4 Hz into 47 kΩ **(calc)**.

### 7.5 Headphone out **(S)**

```
ES8388 LOUT2 (pin 15) ── C29 47 µF (electrolytic) ── R30 10 Ω ── tip  (L)
ES8388 ROUT2 (pin 14) ── C28 47 µF (electrolytic) ── R29 10 Ω ── ring (R)
```

| Headphone impedance | High-pass corner **(calc)** |
|---|---|
| 16 Ω | 1 / (2π x 26 Ω x 47 µF) = **130 Hz** |
| 32 Ω | 1 / (2π x 42 Ω x 47 µF) = **81 Hz** |
| 300 Ω | 11 Hz |

So low-impedance headphones lose bass; see section 12. HPVDD comes from `+3V_A`, so the headphone driver shares the LP2985's 150 mA with the rest of the analog rail.

---

## 8. MIDI, gate and clock

DSP schematic page 4 ([`images/sch_dsp_4_midi_gate_clock.png`](images/sch_dsp_4_midi_gate_clock.png)).

### 8.1 MIDI in **(S, N)**

```
MidiIn ring (pin 2) ── R7 220 Ω ── 6N137 anode (pin 2)    source, DIN pin 4
MidiIn tip  (pin 5) ────────────── 6N137 cathode (pin 3)  sink,   DIN pin 5
D2 1N4148WS reverse across the LED; sleeve not connected
6N137: VCC and enable (pins 8, 7) = +5V, C4 100 nF; output (pin 6) ── UART0RX (GP1), R40 1 kΩ to +3V3_D
```

**TRS Type A** (MMA RP-054): tip = sink, ring = source. The opto isolates the MIDI cable completely; the jack sleeve is left unconnected.

### 8.2 MIDI out **(S, N)**

```
+3V3_D ── R31 33 Ω ── MidiOut ring (pin 2)     source (C14 100 pF decouples +3V3_D at R31)
GP0 ── R32 1 kΩ ── Q1 2N5551 base; emitter GND; collector ── R33 10 Ω ── MidiOut tip (pin 5)   sink (C12 100 pF to GND at the jack)
MidiOut sleeve ── GND
```

* 33 Ω source and 10 Ω sink are the MIDI 1.0 values for a 3.3 V driver. TRS Type A, as for MIDI in.
* **The NPN inverts the UART signal.** With GP0 high (UART idle) Q1 conducts and current flows in the loop, which a receiver reads as a 0. Firmware must invert the TX pin (see section 11).

### 8.3 Gate and clock inputs **(S, N)**

```
GateIn tip (pin 5) ── R37 100 kΩ ──┬── Q3 MMBT3904 base; emitter GND
                                   └── D6 1N4148WS to GND (clamps negative input)
Q3 collector ── GATE_IN (GP14), R38 10 kΩ to +3V3_D, and GATE_LED + R39 1 kΩ from +3V3_D

ClkIn: identical with R21, D5, Q2, R34, CLK_LED + R36 → CLK_IN (GP15)
```

| Quantity | Value **(calc)** |
|---|---|
| Logic | **Inverted**: GP14/GP15 read **low while the input is high** |
| Threshold | About 0.6 to 0.7 V at the jack (one base-emitter drop) |
| Input impedance | About 100 kΩ |
| Input range | Negative inputs are clamped by the diode; large positive inputs only raise base current (10 V gives about 0.1 mA) |
| LED | Lights while the input is high, about 1 mA |

---

## 9. Storage: microSD and FRAM

### 9.1 microSD (CARD1, TF-01) **(S, N)**

| Card pin | Net | Pico |
|---|---|---|
| 2 CD/DAT3 | `SD_SPI_CS` (R19 10 kΩ pull-up) | GP22 |
| 3 CMD | `SPI_DIN` | GP19 (SPI0 TX) |
| 4 VDD | `+3V3_D` (C13 10 µF, C15 100 nF) | |
| 5 CLK | `SPI_CLK` | GP18 (SPI0 SCK) |
| 7 DAT0 | `SPI_DOUT` (R18 10 kΩ pull-up) | GP16 (SPI0 RX) |
| 9 CD (detect switch) | `SD_CD` (R35 10 kΩ pull-up) | GP20 |
| 1 DAT2, 8 DAT1 | not connected | |

SPI mode only. The card shares SPI0 with the `SPI0` header (10.5), which has its own chip select on GP17. Card detect is **active low: `SD_CD` reads low with a card in**, because the socket's switch grounds pin 9 when a card is inserted. This was confirmed on the prototype boards (section 12).

### 9.2 FRAM (U3) **(S, N, D)**

Fujitsu MB85RC64TA, 64 Kbit (8 KB) I²C FRAM on `I2C0`. A0 to A2 and WP tied to GND, so the address is **0x50** and writes are enabled. C5 100 nF decoupling. Larger parts in the same family share the SOP-8 pinout, but check their addressing before swapping.

---

## 10. Control board and headers

Control schematic ([`images/sch_control_board.png`](images/sch_control_board.png)).

### 10.1 Pots

* Three Alps Alpine `RK09L114001T` 10 kΩ pots (`WIPER1` to `WIPER3`), each across `+3V_A` and GND, with 100 nF from wiper to GND on the control board (C5, C4, C3).
* Wipers go through the `A1`, `A2`, `A3` headers to the DSP board, then through 1 kΩ and 100 nF to GP26, GP27, GP28 **(N)**.
* Because the pots and the RP2350 `ADC_VREF` share `+3V_A`, the readings are ratiometric.

| Pot | Header | Pico | ADC |
|---|---|---|---|
| WIPER1 | A1 | GP26 | ADC0 |
| WIPER2 | A2 | GP27 | ADC1 |
| WIPER3 | A3 | GP28 | ADC2 |

### 10.2 Encoder

Bourns `PEC11R-4215F-S0024` with push switch. A, B and SW go to GP7, GP8 and GP9 through the `GPIO1` header, with the common to GND. **No external pull-ups or debounce capacitors**: enable the RP2350 internal pull-ups.

### 10.3 Key switches and MCP23008

* Six Kailh `CPG135001D01` low-profile key switches (Kailh Choc v1 footprint), each between an MCP23008 pin and GND **(S)**:

| Switch | MCP23008 pin |
|---|---|
| SW1 | GP5 (pin 17) |
| SW2 | GP4 (pin 16) |
| SW3 | GP3 (pin 15) |
| SW4 | GP2 (pin 14) |
| SW5 | GP1 (pin 13) |
| SW6 | GP0 (pin 12) |

* MCP23008T-E/SS (U1, SSOP-20) on `I2C0`; A0 to A2 tied to GND, so the address is **0x20**. `RESET#` tied to 3.3 V. `INT` goes to GP6 via `GPIO1`. GP6 and GP7 of the expander are free (not connected).
* **No external pull-ups on the switches**: enable the MCP23008's internal pull-ups (GPPU register).
* R1 and R2 (2.2 kΩ) are a second pair of I²C0 pull-ups, in parallel with R8 and R14 on the DSP board, giving about 1.1 kΩ in total (about 2.6 mA sink at 3.3 V, within the 3 mA I²C limit **(calc)**). Leave them off if you add more pull-ups elsewhere.

### 10.4 OLED

`HS96L03W2C03` 0.96 in 128x64 module (4 pins: GND, VCC, SCL, SDA) on `I2C0`, powered from `+3V3_D` with C2 100 nF. Usual address **0x3C** (SSD1306-type controller; not stated in the BOM).

### 10.5 Header pinouts

All 2.54 mm pitch; **pin 1 is the square pad**. DSP board headers are female sockets on the top side; the matching control board headers are male pins on its bottom side **(N)**.

| Header (DSP board) | Pin 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | Mates with control board |
|---|---|---|---|---|---|---|---|---|---|
| `I2C0` | GND | SCL | GND | SDA | +3V3_D | | | | `I2C0` (pin order reversed) |
| `I2C1` | GND | SCL | GND | SDA | +3V3_D | | | | none |
| `GPIO1` | +3V3_D | +3V3_D | +3V3_D | GP6 | GP7 | GP8 | GP9 | GND | `GPIO1`: INT, ENC_A, ENC_B, ENC_SW on pins 4 to 7 |
| `SPI0` | GND | SCK (33 Ω) | GND | MOSI (33 Ω) | GND | MISO | GND | CS GP17 (33 Ω) | none |
| `3v3_D` | +3V3_D | +3V3_D | GND | GND | | | | | `3v3_D` |
| `A_V` | +3V_A | +3V_A | GND | GND | | | | | `A_V1` |
| `D_V` | +5V | +5V | GND | GND | | | | | none (5 V out) |
| `A1` / `A2` / `A3` | +3V_A | pot wiper | GND | | | | | | `A1` / `A2` / `A3` |
| `PRG1` (SWD) | SWCLK (Pico pin 43) | GND | SWDIO (Pico pin 41) | +3V3_D | | | | | none |

`PRG1`: pin names follow the Pico 2 symbol in the schematic, and the board silkscreen agrees (`3v3 Io G Clk`, read from pin 4 to pin 1). It is wired for SWD only; there is no reset line on it.

Silkscreen labels on the DSP board for `GPIO1` read `3v3, 3v3, 3v3, 06, 07, 08, 09, G`.

---

## 11. Notes for firmware

What a firmware author needs that is not obvious from the pin map:

1. **I²C0 devices:** ES8388 0x10, MCP23008 0x20, OLED 0x3C, FRAM 0x50. `I2C1` has nothing on board.
2. **Codec clocks:** the Pico must supply MCLK on GP21 (use the GPOUT0 clock output) plus BCLK and LRCK as I²S master on GP10/GP11, with GP13 as DAC data and GP12 as ADC data. The ES8388 has a single LRCK pin for both directions.
3. **Codec routing:** use input 1 (LIN1/RIN1) for line in, output 1 (LOUT1/ROUT1) for line out and output 2 (LOUT2/ROUT2) for headphones.
4. **MIDI out is inverted by Q1:** set GP0's output override to invert (for example `gpio_set_outover(0, GPIO_OVERRIDE_INVERT)` in the Pico SDK) so UART idle turns the loop current off. MIDI in (GP1) needs no inversion.
5. **Gate and clock are active low** at GP14/GP15.
6. **Pull-ups to enable:** RP2350 internal pull-ups on GP7, GP8, GP9 (encoder); MCP23008 GPPU on GP0 to GP5 (switches). The switches read low when pressed. MCP23008 `INT` (GP6) can be configured active low or open drain.
7. **SPI0** is shared between the microSD card (CS GP22) and the `SPI0` header (CS GP17); both CS lines have 10 kΩ pull-ups so unused devices stay deselected.
8. **Power switch:** SW1 removes `3V3_EN`, so the firmware gets no warning before power is cut. Keep settings in the FRAM rather than relying on a shutdown routine.

---

## 12. Known issues in this revision

* **The microSD card-detect pull-up (R35) has not been built yet.** The prototype boards had no pull-up on `SD_CD` (GP20), so with no card in the pin floated; R35 (10 kΩ to `+3V3_D`) was added to these design files afterwards. On the prototypes, with the RP2350's internal pull-up on GP20 standing in for R35, card detect read correctly: **low with a card in, high with none**, and taking a card out and putting it back worked in use. R35 does the same job as that internal pull-up, so the polarity is not expected to change, but check it once with and without a card (bring-up step 11) on a board built with R35. Firmware can keep the internal pull-up on either way.

* **Corner holes are 1.6 mm**, too small for M2 (2.2 mm) or M3 (3.2 mm) hardware; the boards are held together by the headers. I used thick copper wire soldered between the boards to hold them together.
* **`GPIO1` header pair is 0.2 mm out of line** between the two boards; it fits, but align it on the next revision.
* **Headphone bass:** 47 µF output capacitors give an 81 Hz corner with 32 Ω headphones (130 Hz with 16 Ω). 220 µF would bring 32 Ω down to about 17 Hz, or the ES8388's capless headphone mode could be used.
* **Ceramic coupling capacitors:** C18, C19, C20 and C23 are 1 µF X5R 0603. At 20 Hz a large share of the signal sits across them (about 35% on line in, about 60% into a 10 kΩ line-out load **(calc)**), where class 2 ceramics add distortion. 10 µF parts would reduce that to under 10%.
* The original key switch footprint is for Kailh Choc v1 (`CPG135001D01`) low-profile switches, which LCSC does not always stock; keyboard-parts suppliers do. Change the footprint if you want standard MX-style switches.
* No ESD protection on the audio, gate and clock jacks (MIDI in is opto-isolated). Fine for a desk toy; add TVS parts for anything that will be plugged and unplugged often.

---

## 13. Bring-up checklist and test points

Suggested order for a first power-on **(calc)**:

1. **Visual:** check the Pico 2 castellations, the ES8388 QFN and the 6N137 for bridges; check C28 and C29 (electrolytic) polarity and the LED orientations.
2. **Without the control board**, SW1 off, plug USB in. `TPVBUS` about 5 V; `FAULT` LED off.
3. **SW1 on:** `POWER` LED on. `TP3vDIG` about 3.3 V, `TP3V_A` about 3.3 V, `D_V` header about 5 V.
4. **Fit the control board.** Repeat the rail checks.
5. **I²C scan on I2C0:** 0x10 (ES8388), 0x20 (MCP23008), 0x3C (OLED), 0x50 (FRAM).
6. **Audio clocks:** with your firmware running, check `TPBCLK1` and `TPLCK1` against your sample rate (BCLK = 64 x fs for 32-bit slots), and MCLK on GP21.
7. **Audio:** loop line in to line out and headphones; check left and right are not swapped (tip = left).
8. **MIDI:** loop MIDI out to MIDI in with a TRS Type A cable; check data arrives uninverted.
9. **Gate and clock:** a 5 V gate should light the LED and pull GP14/GP15 low.
10. **Controls:** each pot full range on GP26 to GP28 (0 to 3.3 V); encoder and switches.
11. **Storage:** read and write the microSD card and the FRAM; check `SD_CD` with and without a card.

### Test points (DSP board)

| Test point | Net | Use |
|---|---|---|
| `TPVBUS` | `VBUS` | USB input |
| `TP3vDIG` | `+3V3_D` | Digital rail |
| `TP3V_A` | `+3V_A` | Analog rail |
| `TPBCLK1` | `I2S_BCLK` | Bit clock |
| `TPLCK1` | `I2S_LRCK` | Word clock |
| `TPDAC1` | `I2S_DAC_DATA` | Data to the codec |
| `TPADC1` | `I2S_ADC_DATA` | Data from the codec |

The test points are 0.5 mm pads: fine for a probe tip, too small for spring-loaded fixture pins.

---

## 14. Parts and manufacturing

### 14.1 Key parts

| Ref | Part | Function | LCSC |
|---|---|---|---|
| U8 | Raspberry Pi Pico 2 | RP2350 module | C41407547 |
| U1 | Everest ES8388 | Stereo audio codec | C365736 |
| U2 | TI TPS25200DRVR | 5 V current limiter / eFuse | C128401 |
| U4 | TI LP2985-33DBVR | 3.3 V 150 mA analog LDO | C95414 |
| U3 | Fujitsu MB85RC64TAPNF | 64 Kbit I²C FRAM | C43379785 |
| U6 | Lite-On 6N137S | MIDI in optocoupler | C92651 |
| Q1 | KEC 2N5551S | MIDI out driver | C112669 |
| Q2, Q3 | MMBT3904 | Gate and clock buffers | C20526 |
| D1 | Diodes D5V0L1B2WS-7 | VBUS TVS | C182013 |
| D3, D4 | BAT54S | Line-in clamps | C7420333 |
| CARD1 | Yuandi TF-01 | microSD socket | C2889257 |
| 7 jacks | BOOMELE PJ-307C | 3.5 mm stereo jacks | C16684 |
| SW1 (DSP) | MSK12C02 | Power slide switch | C431540 |
| U1 (control) | Microchip MCP23008T-E/SS | I²C I/O expander | C629435 |
| U2 (control) | HS96L03W2C03 | 0.96 in 128x64 OLED | C5248080 |
| ENC1 | Bourns PEC11R-4215F-S0024 | Rotary encoder | C143790 |
| WIPER1 to 3 | Alps Alpine RK09L114001T | 10 kΩ pots | C470463 |
| SW1 to SW6 (control) | Kailh CPG135001D01 | Low-profile key switches | C400229 |

Full grouped BOMs: [`bom/dsp_board_bom.csv`](bom/dsp_board_bom.csv) and [`bom/control_board_bom.csv`](bom/control_board_bom.csv). They are EasyEDA exports in UTF-16 with tab separators; most spreadsheet programs open them directly.

Counts from the CPL files **(C)**:

| Board | Placed items | Top | Bottom | SMD | Through-hole |
|---|---|---|---|---|---|
| DSP board | 123 (including 7 test points) | 123 | 0 | 105 | 18 |
| Control board | 26 | 11 | 15 | 8 | 18 |

### 14.2 Assembly notes

* **DSP board:** single-sided assembly. Built with JLCPCB PCBA for almost everything; the jacks, electrolytic capacitors and ferrite bead were hand-soldered on the prototype to save on assembly fees.
* **Control board:** hand-soldered. Everything is through-hole except the MCP23008 (SSOP-20, 0.65 mm pitch: use plenty of flux), C1 to C5, R1 and R2, which are on the bottom side.
* The 7 test points are bare pads with no part number; exclude them from a PCBA order.
* The CPL columns (`Designator, Device, Footprint, Mid X, Mid Y, Ref X, Ref Y, Pad X, Pad Y, Pins, Layer, Rotation, SMD, Comment, Name`) are the EasyEDA / JLCPCB pick-and-place export; coordinates are in millimetres and Y is negative.
* Both boards are 4-layer, 85 x 85 mm. The Gerber zips include the flying-probe netlist, so you can order electrical test.

---

## 15. Licence and credits

Copyright (C) 2026 Louis Brooks.
This source describes Open Hardware and is licensed under the CERN-OHL-S v2. You may redistribute and modify this source and make products using it under the terms of the CERN-OHL-S v2. This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions. Source location: https://github.com/louiscbrooks23/pico2-synthpi.

As required by the licence, if you make products from this design, keep this source location (or the location of your modified source) with them.
