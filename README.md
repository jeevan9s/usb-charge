# usb-charge

Compact USB power bank for mobile charging. 

### Status

> - PCB is currently in fabrication
> - Firmware is in development

<details>
<summary><strong>Table of Contents</strong></summary>

- [usb-charge](#usb-charge)
    - [Status](#status)
  - [Overview](#overview)
  - [Features](#features)
  - [Implementation](#implementation)
  - [Architecture](#architecture)
  - [Hardware](#hardware)
    - [Power](#power)
      - [Runtime Calculations](#runtime-calculations)
      - [Battery Circuits](#battery-circuits)
      - [USB-PD \& Charging Circuits](#usb-pd--charging-circuits)
      - [Local Power Supply Circuits](#local-power-supply-circuits)
    - [Control \& Logic](#control--logic)
      - [Microcontroller](#microcontroller)
      - [IMU](#imu)
  - [Gallery](#gallery)

</details>

I built this bank because I needed a mobile power supply. 

<table width="100%">
  <tr>
    <td width="50%">
      <img src="/media/board-f.png" width="100%">
    </td>
    <td width="50%">
      <img src="/media/board-b.png" width="100%">
    </td>
  </tr>
</table>

## Overview

An emphasis on utility is important to me when building, and I've never personally owned a power bank, so I thought to build one myself. 

Initially, the goal was to build a power bank that I could use for quick charges where wall-charging was unavailable. With the holiday season approaching, I decided to turn that aim into a compact, engineered device I could gift to friends and family. 

It's now December, the PCB is in fabrication, and I am writing firmware. 

## Features

- Compact footprint (60 mm × 72 mm x 15mm)
- Battery status and motion-based indication 
- Custom acrylic enclosure (being designed)

## Implementation

The board and its schematics were designed in `KiCad 10`. 

For firmware, I'm using the `STM32 HAL` in `VSCode` through `PlatformIo`. 

The 3D enclosure is being designed in `Fusion360`. 

## Architecture

<p align="center">
  <img src="/media/sys-arc.png" width="850">
</p>

The bank's architecture is relatively simple and consists of several primary components, and a few bidirectional and single-ended paths.  

The battery side is met with an input protection and conditioning circuit (separate from the battery pack's built-in protection board), consisting of a fuse & TVS diode for secondary OV/OC protection, FET-based RPP, and capacitors for bulk decoupling.
- The positive line is also tapped by a sensing IC that sends data over I2C to the system microcontroller.

An IMU is connected to the same I2C bus for motion-based indication. 
- The microcontroller is flashed with an SWD interface, and additionally connects to an RGB LED for dynamic indication.

Back to the battery, the conditioned line then feeds the battery charger which has a buck-boost stage; this is the central point of voltage conversion for charging the phone or charging the bank. Its bidirectionality is enforced by the USB-PD controller which connects to the charger for the power supply, and the USB-C connector for configuration/instructions and power. 

The buck-boost stage of the battery charger has a narrowed VDC output which serves as inputs for two separate buck-boost converters, for 3.3V and 5V rails. 
- The 3.3V rail powers logic peripherals and the microcontroller.
- The 5V rail acts as an input for the PD controller. 

Technical details along with circuit snippets and calculations are provided in the following section.

## Hardware

<table>
  <tr>
    <td width="50%">
      <img src="/media/pcb.png">
    </td>
    <td width="50%">
      <img src="/media/sch.png">
    </td>
  </tr>
</table>

### Power 

#### Runtime Calculations

#### Battery Circuits

#### USB-PD & Charging Circuits

#### Local Power Supply Circuits

### Control & Logic

#### Microcontroller

#### IMU

## Gallery

<p align="center">
  <img src="/media/images/{{gallery_1.jpg}}" width="850">
</p>

<p align="center">
  <img src="/media/images/{{gallery_2.jpg}}" width="850">
</p>

---
*Jeevan Sanchez, 2026*
