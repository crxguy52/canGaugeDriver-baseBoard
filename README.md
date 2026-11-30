# canGaugeDriver – Base Board

I/O carrier board that lets a CANBed (ATmega32U4 + CAN controller) read data off a CAN bus and drive the factory gauges and warning lamps in an **NB Miata** instrument cluster. Useful for standalone ECU / engine-swap setups where the cluster no longer gets its original signals.

## Firmware

| CANBed variant | Firmware |
|---|---|
| [CANBed](https://longan-labs.cc/products/1030008) (MCP2515, classic CAN) | [crxguy52/canGaugeDriver](https://github.com/crxguy52/canGaugeDriver) |
| [CANBed FD](https://longan-labs.cc/products/1030009) (MCP2517FD, CAN FD) | [crxguy52/canGaugeDriver-FD](https://github.com/crxguy52/canGaugeDriver-FD) |

![Board, 3D render](docs/images/board_iso.png)

| Top | Bottom |
|---|---|
| ![Top](docs/images/board_top.png) | ![Bottom](docs/images/board_bottom.png) |

> J2 (Molex) and DB1 (DB9) have no 3D models, so the renders show them as bare pads.

## Overview
- **CAN** comes in on J2 (pins 9/23) and is passed through to the DB9 that plugs into the CANBed.
- **Inputs**: 2 digital + 4 analog, each conditioned on the bottom side before reaching the micro.
- **Outputs**: 10 open-drain, low-side channels (2× TPL7407LA, 7 channels each; 4 spare channels on U2 are unused). Each output has an optional 10k pull-up to VIN footprint.
- **Board**: 80 × 41.4 mm, 2-layer. All passives are on the bottom side, with hand-solder footprints.

## Documentation

- [Schematic (PDF)](docs/canGaugeDriver_schematic.pdf)
- [J2 pinout and harness splice map](docs/J2_pinout.xlsx)

## Files

| Path | Contents |
|---|---|
| `canGaugeDriver.kicad_*` | KiCad 10 project (schematic, PCB) |
| [docs/canGaugeDriver_schematic.pdf](docs/canGaugeDriver_schematic.pdf) | Schematic PDF |
| [docs/J2_pinout.xlsx](docs/J2_pinout.xlsx) | Harness pinout and splice map |
| `docs/*.pdf` | Datasheets (TPL7407LA, MCP2515, ATmega32U4, connectors) |
| `lib/` | Project symbols and footprints |
| `ref/` | CANBed reference designs, imported from Eagle |
