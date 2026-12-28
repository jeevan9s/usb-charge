# Hardware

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
| Battery connector | Two-pin `JST-XH` |
| USB connector | USB-C receptacle |

## System Architecture

The battery input passes through secondary over-current and over-voltage protection, FET-based reverse-polarity protection, and bulk decoupling. A `MAX17048` monitors the positive battery line and sends readings to the microcontroller over I2C; an `LSM6DS3` on the same bus provides motion sensing. The microcontroller connects to an RGB LED and is programmed through SWD.

The conditioned battery line feeds the `BQ25798` charger. With the `TPS25751D` coordinating USB Power Delivery, the charger can convert incoming `VBUS` to supply `VSYS` and charge the battery in sink mode, or boost battery power to `VBUS` in source mode. Downstream buck-boost converters generate 3.3 V for logic and peripherals and 5 V for the PD controller.

![System architecture](../media/sys-arc.png)

## Power

Power distribution centers on a single-cell LiPo battery, a bidirectional buck-boost charger, and separate regulated logic rails. The battery input includes secondary protection and monitoring.

| Rail / function | Configuration |
|---|---|
| Battery | 5000 mAh, 3.7 V nominal |
| Input connector | Two-pin `JST-XH` |
| Over-current protection | `SF-1206SP600M-2` one-time fuse, 6 A, 24 V |
| Transient protection | `SMF6V0A` TVS diode, 6 V reverse standoff |
| Reverse-polarity protection | `AO3401A` P-channel MOSFET |
| Battery monitoring | `MAX17048`, I2C |
| Charger | `BQ25798` buck-boost charger |
| USB-PD | `TPS25751D` controller and USB-C receptacle |
| Logic rails | `TPS6303x` converters for 3.3 V and 5 V |

### Theoretical Charging Times

These are preliminary estimates based on the listed battery capacity, nominal voltages, and 90% efficiencies. They are theoretical and do not establish measured charging performance.

<details>
<summary>Assumptions, equations, and calculation checks</summary>

**Values**

| Parameter | Value |
|---|---:|
| Battery capacity | 5000 mAh |
| Nominal battery voltage | 3.7 V |
| Battery energy (`5 Ah × 3.7 V`) | 18.5 Wh |
| Phone battery capacity | 5000 mAh |
| Phone nominal voltage | 3.85 V |
| USB output efficiency | 90% |
| Charging efficiency | 90% |

**Phone charging estimate**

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

**Bank recharge estimate**

$$
t_{\text{recharge}} = \frac{E_{\text{battery}}}{P_{\text{USB input}}\times\eta_{\text{charge}}}
$$

| USB input power | Estimated recharge time |
|---:|---:|
| 15 W | 1.37 hours |
| 20 W | 1.03 hours |
| 27 W | 0.76 hours |

These times use 18.5 Wh battery energy and 90% charging efficiency.

**Maximum USB output estimate**

For a 5 A maximum battery discharge current:

$$
P_{\text{USB,max}} = V_{\text{battery}}\times I_{\text{battery,max}}\times\eta_{\text{discharge}}
$$

At 3.0 V:

$$
P_{\text{USB,max}} = 3.0\times5\times0.90 = 13.5 \text{ W}
$$

| Battery voltage | Maximum USB output at 5 A |
|---:|---:|
| 3.0 V | 13.5 W |
| 3.7 V | 16.65 W |

**Calculation discrepancy:** The 1.07-hour phone estimate assumes a 20 W USB output, while the stated 5 A battery-current limit yields 13.5 W at 3.0 V and 16.65 W at the 3.7 V nominal voltage. The 20 W charging-time result is therefore theoretical and is not supported by the stated current limit without additional operating assumptions.

</details>

### Battery Circuits

The battery input circuit provides secondary over-current and transient protection, reverse-polarity protection, decoupling, and battery monitoring. The selected connector is a two-pin `JST-XH` to match the LiPo battery plug.

<details>
<summary>Battery input and protection details</summary>

The positive `VBATT` line first passes through a one-time fuse sized for the battery's maximum discharge current with a 1.25× safety margin, specified as a 6 A rating. The selected fuse is the Bourns `SF-1206SP600M-2`, rated 6 A and 24 V; a one-time fuse was chosen instead of a PTC resettable fuse for its smaller footprint and higher voltage rating.

A unidirectional `SMF6V0A` TVS diode is reverse-biased across the battery lines for ESD and transient protection. Its reverse standoff voltage is 6 V (above the approximately 4.2 V battery peak), breakdown voltage is 6.67 V, and clamp voltage is 10.3 V.

An `AO3401A` P-channel MOSFET provides reverse-polarity protection. Its gate connects to `GND` / battery negative (`BATT_NEG`), its drain to `VBATT`, and its source to the next stage of the input circuit. In correct polarity, the gate is at 0 V while the source is positive, allowing power through; with reversed polarity, the gate and source are at the same potential, blocking power.

The bulk-decoupling stage consists of a 100 µF electrolytic capacitor and two 10 µF ceramic capacitors. The positive battery line is also monitored by a `MAX17048`, which sends readings to the microcontroller over I2C.

![Battery input circuit](../media/batt-in.png)

</details>

### USB-PD and Charging Circuits

The primary charging system consists of a `BQ25798` charger buck-boost IC and a `TPS25751D` USB-PD controller connected to the USB-C receptacle. The PD controller negotiates and routes power for charging the bank or supplying a connected phone.

<details>
<summary>USB-PD and charger circuit details</summary>

The USB-C `CCx` pins connect to the `TPS25751D` for power negotiation. A switched path between the `TPS25751D` and `BQ25798` follows the negotiated PD state: in sink mode, the charger converts incoming `VBUS` to provide `VSYS` and charge `VBATT`; in source mode, it boosts `VBATT` to `VBUS` to power a connected device.

The `TPS25751D` acts as an I2C controller to configure and monitor the `BQ25798` for the negotiated source/sink state. A second interface exposes status and control to the MCU. The `BQ25798` regulates charging voltage and current into `VBATT` and supplies `VSYS` across varying input voltages; `VSYS` feeds the downstream converters.

**`BQ25798` connections and components**

- `VBATT` is decoupled by two parallel 10 µF capacitors to address derating and minimize ESL. The `BAT` sensing pin is tapped through a 100 resistor.
- The switched `VBUS` input is decoupled by 100 nF and 10 µF capacitors.
- The synchronous buck-boost stage uses a 1 µH inductor and two 47 nF bootstrap capacitors. The design targets 1.5 MHz switching to limit inductor ripple current.
- `VSYS` has a local 100 nF high-frequency capacitor and several 10 µF capacitors.
- `VAC` monitors input voltage and is tied to `VBUS`.
- `REGN`, the internal LDO bias rail for analog gate-drive circuitry, is decoupled with 4.7 µF as specified in the datasheet. It also references the `TS` thermistor-sense pin, which is fed by a symmetric resistive divider simulating room temperature. The input current limit is set using `REGN`.
- `PROG` is connected to `GND` through a 3 kΩ resistor to set a 1.5 MHz switching frequency.
- `PMID` is buffered with several capacitors for high-frequency switching currents and voltage spikes.
- The open-drain `STAT` pin connects to the MCU and a pull-up rail for charging-status monitoring.
- USB `DM/DP` pins support legacy and non-standard adapter detection.
- An I2C bus connects the `TPS25751D` as controller to the charger's I2C and interrupt pins.

**`TPS25751D` connections and components**

- USB `VBUS` is stabilized with several 10 nF capacitors for high-frequency decoupling and one 4.7 µF capacitor for local bulk storage. The `CCx` connections support PD negotiation.
- The internal 1.5 V and 3.3 V LDO rails are decoupled with 10 µF capacitors.
- The main `PPHV` output is the switched path to the `BQ25798`; it is stabilized by two 22 µF capacitors and a 100 nF capacitor.
- `PP5V` connects to a buck-boosted rail derived from `VSYS`.
- `ADCIN1` selects the I2C target address index; tying it to `LDO_3V3` selects top code (7).
- `ADCIN2` selects the dead-battery boot configuration; tying it to `LDO_3V3` selects top code (7).
- One I2C interface acts as controller and connects to the `BQ25798` for PD detail transfer; another acts as target and connects to the microcontroller.

![USB-PD and charging circuit](../media/chrg.png)

</details>

### Local Power Supplies

The `BQ25798` system output feeds two `TPS6303x` buck-boost converters for local logic supplies. The 3.3 V rail uses a fixed-voltage variant, while the 5 V rail uses an adjustable variant.

<details>
<summary>Local converter details</summary>

The 3.3 V supply circuit uses a 1.5 µH inductor and input and output capacitors. The 5 V circuit is otherwise equivalent, with a resistive voltage divider setting `V_fb` for the output voltage.

</details>
