# 65x Bus Monitor/Breakout Card

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

A passive bus monitoring card for the 65x Bus system.

## Overview

The Monitor/Breakout card provides passive or near-passive monitoring of the system bus. It exposes all relevant bus signals to external headers for connection to logic analyzers, oscilloscopes, or other debugging tools.

This card is an ideal first board to build as it requires minimal components and allows verification of bus activity before committing to more complex designs.

### Features

- Passive bus monitoring (high-impedance)
- Two 2×20 IDC headers for logic analyzer connection
- Address bus, data bus, and control signals exposed
- Optional 74HCT245 buffering
- Standard 100mm Eurocard depth

## Specifications

| Parameter | Value |
|-----------|-------|
| Board Format | Eurocard 3U, 160mm × 100mm |
| Headers | 2× 40-pin IDC (0.1" pitch) |
| Buffering | Optional (74HCT245) |
| Power | +5V from backplane, < 50 mA |

## Header Pinouts

### Header A — Address Bus
| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | A0 | 2 | GND |
| 3 | A1 | 4 | GND |
| ... | ... | ... | ... |
| 31 | A15 | 32 | GND |

### Header B — Data + Control
| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | D0 | 2 | GND |
| ... | ... | ... | ... |
| 17 | PHI2 | 18 | GND |
| 19 | RW_n | 20 | GND |

## Hardware

KiCad project files are located in the `/hardware/` directory.

### Status

🚧 **In Development**

## Related

- [65x Bus Specification](https://github.com/carledwards/65x-bus-spec) — Full bus specification and documentation

## License

This work is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

You are free to use, modify, and manufacture this design for personal, non-commercial purposes with attribution. Commercial use requires permission from the author.

