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
  - [Architecture](#architecture)
  - [Implementation](#implementation)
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

I built {{project-name}} because {{main reason or problem i wanted to solve}}.

<table>
  <tr>
    <td width="50%">
      <img src="/media/board-f.png">
    </td>
    <td width="50%">
      <img src="/media/board-b.png">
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

## Architecture

<p align="center">
  <img src="/media/images/{{system-architecture.png}}" width="850">
</p>

{{how the main parts or layers fit together}}

## Implementation

The board and its schematics were designed in `KiCad 10`. 

For the firmware, I used the `STM32 HAL` in `VSCode` through `PlatformIo`. 

The 3D enclosure was designed in `Fusion360`. 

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
