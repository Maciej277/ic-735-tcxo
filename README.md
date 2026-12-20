# TCXO for Icom IC-735

Independent TCXO reference oscillator replacement for the Icom IC-735 HF transceiver.

## Features

- Improved frequency stability compared with the original reference oscillator
- Designed as a replacement/add-on board for the IC-735
- EasyEDA schematic and PCB files included

## Project status

- Hardware: Tested and ready to use
- PCB revision: Rev. A
- Last tested: 20-12-2026

## Important

This is an independent modification and is not affiliated with Icom Inc.

Verify the oscillator frequency, supply voltage and connection points
against the service manual of your IC-735 before installation.

## Repository contents

- `hardware/` — schematic, PCB, Gerbers and BOM
- `docs/` — assembly, installation and calibration instructions
- `photos/` — board and installation photographs
- `CHANGELOG.md` — revision history

# Installation

1. Desolder and remove the old crystal oscillator
2. Make a GND connection to the pin on side shown on the picture
3. Solder in the boards two pins to the old XTAL place
4. Solder the 5V connection to the inductor as shown on the picture
