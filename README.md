# usb-charge

A compact USB power bank for mobile charging.

**Status:** PCB is in fabrication; firmware and the acrylic enclosure are in development.

<details>
<summary>Contents</summary>

- [usb-charge](#usb-charge)
  - [Overview](#overview)
  - [Hardware](#hardware)
  - [System Architecture](#system-architecture)
  - [Power](#power)
  - [Firmware](#firmware)
  - [Networking and GUI](#networking-and-gui)
  - [Mechanical](#mechanical)
  - [Known Issues](#known-issues)
  - [Gallery](#gallery)
  - [Folder Structure](#folder-structure)

</details>

---

## Overview

I started this project because I needed a mobile power supply and wanted to build a power bank of my own. It grew into a compact device intended for quick charges away from a wall outlet and as a gift for friends and family.

| Board specification | Placeholder image |
|---|---|
| ![Board specification](media/board-spec.jpeg) | ![Placeholder image](media/placeholder.svg) |

## Hardware

The design combines battery charging and USB Power Delivery with a microcontroller, sensing, and regulated logic supplies. The custom board and schematics were designed in KiCad 10; the PCB is in fabrication.

| Subsystem | Component / configuration |
|---|---|
| MCU | `STM32C031` F4P variant, 20-pin TSSOP, 16 KB flash |
| Battery monitor | `MAX17048`, I2C |
| Charger / buck-boost | `BQ25798`, bidirectional battery charging and system supply |
| USB-PD controller | `TPS25751D`, USB-C power negotiation |
| Local supplies | `TPS6303x` buck-boost converters for 3.3 V and 5 V |
| IMU | `LSM6DS3`, 6-axis, I2C |
| RGB indicator | `WS2182B`, addressable |

**Full hardware spec:** [Hardware circuits and power calculations](docs/hardware.md)

## System Architecture

The protected battery input feeds the `BQ25798` charger and the battery monitor. The `TPS25751D` handles USB-C Power Delivery negotiation, allowing the charger to supply `VSYS` and charge the battery in sink mode or boost battery power to `VBUS` in source mode.

The `STM32C031` reads the `MAX17048` battery monitor and `LSM6DS3` IMU over I2C, and drives the RGB status LED. `TPS6303x` converters provide 3.3 V for logic and 5 V for the PD controller.

![System architecture](media/sys-arc.png)

## Power

Power distribution centers on a single-cell LiPo battery, a bidirectional buck-boost charger, and separate regulated logic rails. The battery input includes secondary protection and monitoring; see the hardware deep dive for component details and calculated limits.

| Rail / function | Configuration |
|---|---|
| Battery | 5000 mAh, 3.7 V nominal |
| Input connector | Two-pin `JST-XH` |
| Protection | `SF-1206SP600M-2` fuse (6 A, 24 V), `SMF6V0A` TVS, `AO3401A` reverse-polarity MOSFET |
| Charger | `BQ25798` buck-boost charger |
| USB-PD | `TPS25751D` controller and USB-C receptacle |
| Logic rails | `TPS6303x` converters for 3.3 V and 5 V |

**Power-path and calculation notes:** [Hardware and power details](docs/hardware.md#power)

## Firmware

Firmware is being developed with the STM32 HAL in VS Code through PlatformIO. The currently documented functions are battery-status and motion-based indication.

**Full firmware spec:** [Firmware details and documented gaps](docs/firmware.md)

## Networking and GUI

The current project documentation does not specify network services, endpoints, or a GUI. No network or GUI behavior is described as implemented.

## Mechanical

The enclosure is planned as a custom acrylic design around the compact power-bank PCB. It is being designed in Fusion 360.

| Assembly | Documented status |
|---|---|
| Acrylic enclosure | In design |
| Overall device dimensions | 60 mm × 72 mm × 15 mm |

**Full mechanical spec:** [Mechanical design details](docs/mechanical.md)

## Known Issues

No verified hardware errata are documented; the following project work remains in progress.

| Area | Current status |
|---|---|
| PCB | In fabrication |
| Firmware | In development |
| Enclosure | In design |

## Gallery

![PCB layout](media/pcb.png)

*PCB layout.*

![Schematic](media/sch.png)

*Project schematic screenshot.*

## Folder Structure

| Directory | Contents |
|---|---|
| [`docs/`](docs/) | Hardware, firmware, and mechanical references |
| [`kicad/`](kicad/) | PCB and schematic design, libraries, and 3D models |
| [`media/`](media/) | Project images, schematics, and circuit diagrams |

---

*Jeevan Sanchez, 2026*