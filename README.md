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
      - [Theoretical Charging Times](#theoretical-charging-times)
      - [Summary](#summary)
      - [Battery Circuits](#battery-circuits)
      - [USB-PD \& Charging Circuits](#usb-pd--charging-circuits)
      - [Local Power Supply Circuits](#local-power-supply-circuits)
      - [Microcontroller \& Peripherals](#microcontroller--peripherals)
  - [Firmware](#firmware)
  - [Enclosure](#enclosure)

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

- Compact footprint (60 mm × 72 mm × 15 mm)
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

Back to the battery, the conditioned line then feeds the battery charger which has a buck-boost stage; this is the central point of voltage conversion for charging the phone or charging the bank. Its bidirectionality is enforced by the USB-Power Delivery (PD) controller which connects to the charger for the power supply, and the USB-C connector for configuration/instructions and power. 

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

This section will explore the composition of the project's electronics in terms of distinct subsystems. 

### Power 

As shown by the architecture diagram and the following sections, the power subsytem is composed of battery protection/conditioning and sensing, battery charging with an integrated buck-boost charger, and bidirectional phone charging with a USB-PD controller hooked up to the charger IC. 

#### Theoretical Charging Times

Here are some preliminary calculations for charging times; for both phone and bank charging. 

**Values**

| Parameter | Value |
|---|---:|
| Battery capacity | 5000 mAh |
| Nominal battery voltage | 3.7 V |
| Battery energy (5 * 3.7) | 18.5 Wh |
| Phone battery capacity | 5000 mAh |
| Phone nominal voltage | 3.85 V |
| USB output efficiency | 90% |
| Charging efficiency | 90% |

**Phone Charging Time**

$$
E_{\text{phone}} = \frac{5000 \times 3.85}{1000} = 19.25 \text{ Wh}
$$

$$
t_{\text{phone}} = \frac{E_{\text{phone}}}{P_{\text{USB}}\times\eta_{\text{discharge}}}
$$

At 20 W USB output:

$$
t_{\text{phone}} = \frac{19.25}{20 \times 0.90} = 1.07 \text{ hours}
$$

Usable power-bank energy:

$$
E_{\text{usable}} = 18.5 \times 0.90 = 16.65 \text{ Wh}
$$

$$
\text{Phone charge percentage} = \frac{16.65}{19.25}\times100 = 86.5\%
$$

**Bank Recharge Time**

$$
t_{\text{recharge}} = \frac{E_{\text{battery}}}{P_{\text{USB input}}\times\eta_{\text{charge}}}
$$

**Maximum USB Output Power**

For a 5 A maximum battery discharge current:

$$
P_{\text{USB,max}} = V_{\text{battery}}\times I_{\text{battery,max}}\times\eta_{\text{discharge}}
$$

At 3.0 V:

$$
P_{\text{USB,max}} = 3.0\times5\times0.90 = 13.5 \text{ W}
$$

#### Summary

| Calculation | Power | Estimated result |
|---|---:|---:|
| Phone charging time (theoretical) | 20 W | 1.07 hours |
| Phone charge capacity | — | 86.5% |
| Bank recharge time | 15 W | 1.37 hours |
| Bank recharge time | 20 W | 1.03 hours |
| Bank recharge time | 27 W | 0.76 hours |
| Maximum USB output at 3.0 V battery | 5 A | 13.5 W |
| Maximum USB output at 3.7 V battery | 5 A | 16.65 W |

#### Battery Circuits

At a high-level, the **input** battery circuit is a connector interface with secondary OC/OV protection, FET-based RPP, and a electrolytic + ceramic decoupling circuit (bulk). 
 
- The connector selected was a two-pin `JST-XH` for easy intergration with the LiPo battery's plug. 

Connected with localized pours, the first circuit element hit by the positive `VBATT` rail is a one-time fuse rated for the battery's maximum discharge current with a safety margin (1.25x) applied (6A rating)
- The fuse I selected is a Bourns 6A 24V `SF-1206SP600M-2`
- For most of my builds I use PTC resettable fuses, but I went with a one-time here for its smaller footprint with a larger voltage rating. 

Then, `VBATT` hits a unidirectional TVS diode in reverse-bias between the battery lines for ESD and transient voltage protection.
- I selected a `SMF6V0A` rated which has a reverse standoff voltage of `6V` (VBATT peaks at around 4.2V). It breaks down @ `6.67 V` and clamps @ `10.3V`, and is compact with the SMF package. 

After the secondary OC/OV protection stages, the battery lines are connected to an `AO3401A` PMOS for RPP. 
- The gate of the PMOS connects to `GND` or the battery's negative terminal, the drain connects to `VBATT`, and the source is tied to the next phase of the battery input circuit. 
- Using PMOS transistor logic, the drain and source will connect when $V_{\text{gate}} < V_{\text{source}}$. 
  - In the case of correct polarity, `VBATT = BATT_POS` since the PMOS gate will see 0V (BATT_NEG), properly delivering power to the board. 
  - Incorrect polarity blocks power delivery since the PMOS gate will see `BATT_POS`, setting $V_{\text{gate}} = V_{\text{source}}$.

Finally, `VBATT` hits a bulk-decoupling stage consisting of a 100uF electrolytic capacitor and two 10uF ceramic capacitors. 
- It is also tapped by a `MAX17048` power monitor that transmits its readings over I2C to the microcontroller. 

See the figure below for a circuit snippet. 

<img src="/media/batt-in.png" width="100%">

#### USB-PD & Charging Circuits

These circuits form the primary system for both phone and bank charging, consisting of a `BQ25798` charger buck-boost IC and a `TPS25751D` USB-PD controller which connects to the USB-C receptable. 

Before getting into the circuits, I'm going to break down the power/operational flow at a high level. 

- Between the USB-C receptable and the `TPS25751D`, CCx pins are shared which serve as a platform for establishing power negotiation contracts. 
- A shared path between the `TPS25751D` and `BQ25798` is switched according the PD negotiation, while the `BQ25798` either converts incoming `VBUS` (USB power line) to run its output `VSYS` and charge `VBATT`, putting the device in **sink** mode (charging bank) or boosts `VBATT` back out to `VBUS` to power the phone/mobile device in **source** mode. 
- The `TPS25751D` acts as an I2C controller to configure and monitor the `BQ25798` based on the negotiated USB-C source/sink state. It also includes a second interface to expose status and control to the MCU. 
- The `BQ25798` uses its buck-boost stage to regulate charging current/voltage into `VBATT` and supply `VSYS` across varying voltages. `VSYS` feeds downstream converters for logic supply. 


I'll begin with a description of the wiring for the `BQ25798`. 

At the battery input, `VBATT` is decoupled with two 10uF caps in paralell. 
- The redudancy in capacitors is to combat derating and minimize ESL. 
- `VBATT` is tapped through a 100 resistor to the `BAT` sensing pin. 

The other input `VBUS` represents the switched path coming from from the `TPS2571D` and is decoupled redundantly with 100nF and 10uF capacitors. 

The synchronous buck-boost stage is driven by a 1uH inductor with two 47nF boostrap capacitors.
- Sized for higher-frequncy operation (1.5 MHz) to limit inductor ripple current. 
- Its output `VSYS` is decoupled with a local HF (100nF) capacitor, and several 10uF capacitors in paralell. 

Sensing and bias inputs such as `VAC` and `REGN` are connected to their respective endpoints.
- `VAC` pins monitor the input voltage and are tied to `VBUS` in the schematic. 
- `REGN` is the bias rail for the internal LDO for analog gate drive circuitry, and is decoupled with a 4.7uF capacitor as per the datasheet. 
  - It also serves as a reference for the thermistor sense pin `TS`, which I'm feeding with a simulated room temperatuer reading using a symmetric resistive voltage divider.
  - The input current limit is set to REGN to set the max. input current.
  
The `PROG` strapping pin is connected to GND via a 3k resistor to set the switching frequency to 1.5MHz.

Switching and transient buffer through the `PMID` pin, hooked up to several capacitors to absorb HF switching currents and voltage spikes. 

An open-drain `STAT` pin is used to monitor charging status, connected to the MCU and pullup rail. 

The USB `DM/DP` pins are also connected for legacy and non-standard adapter detection. 

Finally, a I2C bus with the `TPS2571D` acting as a controller, is connected to the I2C and interupt pins. 

The central path between the USB-C receptable and the `TPS25751D` is at the `VBUS` pin, which stabilizes the `USB-VBUS` rail with several 10nF capacitors for high-frequency decoupling and a single 4.7uF capacitor for local bulk storage.

- The `CCx` connections are also established for PD negotiation. 

The `TPS25751D` has internal LDOs (1.5V, 3.3V) that are connected to 10u capacitors for decoupling. 

Its main output is `PPHV`, the switched path connecting to the `BQ25798`. It is stabilized by a series of capacitors (2x22uF, 100nF). 

- The `PP5V` pin (5V supply) is connected to a buck-boosted rail derived from `VSYS`. 

The `ADCIN1/2` pins are analog configuration inputs. 
- `ADCIN1` is the I2C target address index. -> Tied to `LDO_3V3` selects top code (7)
- `ADCIN2` is the dead-battery boot config. -> Tied to `LDO_3V3` selects top code (7)

Two I2C interfaces are supported with this chip.
- One acts as a controller, connecting to the `TPS2571D` for PD detail transfer. 
- Another acts as a target, connecting to the microcontroller.

The figure below is a snippet for this circuit.

<img src="/media/chrg.png" width="100%">

#### Local Power Supply Circuits

As I mentioned in the previous section, the system output of the `BQ25798` feeds two buck-boost converters. I selected the `TPS6303x` buck-boost converters. 

- For the 3.3V supply, I went with the fixed voltage variant, and implemented a simple circuit around it, composed of a 1.5uH inductor, and input/output capacitors. 
- The 5V supply circuit uses the settable voltage variant. The circuit is equivalent, except for a resistive voltage divider setting $V_{\text{fb}}$ for the 5V output.

#### Microcontroller & Peripherals

For microcontroller selection, capability and cost were two important factors in making my decision. There isn't a lot of processing/computation being performed by this board, so I narrowed my selection down to the `STM32C031` series. 

I ended up going with the `F4P` variant for 20-pins (maybe could have downsized), 16 KB flash, and TSSOP package. 

Other peripherals include a `WS2182B` adressable RGB for dynamic LED indication, and a 6-axis IMU `LSM6DS3` for motion-based indication. 

## Firmware

- in development. 

## Enclosure 

- in development.

---
*Jeevan Sanchez, 2026*
