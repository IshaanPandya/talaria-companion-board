# TALARIA Companion Board

The electronics board for **TALARIA, a hopping drone that maps soil conditions by taking a measurement every time it lands**. This ESP32-S3 board is meant to run the hop logic, read the foot sensors, drive the leg servos and talk to the flight controller. It is designed in KiCad 10.

> **Status: v0, work in progress.** The schematic is drafted. The PCB has not been laid out, and there is no firmware in this repo. **Not ready to manufacture**; see [Known issues](#known-issues).

![Schematic](docs/schematic.svg)

[Schematic as PDF](docs/schematic.pdf)

## About TALARIA

TALARIA is a small quadcopter on a spring-loaded "pogo" leg. The spring returns most of each landing's energy, so the propellers only add a short burst per hop instead of holding the drone up continuously. Sensors in the foot turn every bounce into a soil reading. The name comes from Hermes' winged sandals: it hops, and it flies.

**Why hop?** Soil moisture and compaction vary a lot across a field or golf green, but they are often checked by hand at only a few spots. Flying drones can't touch the soil and have short flight times, while ground robots are slow and get stuck on rough terrain. Hopping makes contact with the ground and is intended to use less energy than hovering.

**Planned system** (from the project proposal; not all of it is built):

- **Airframe:** a roughly 3-inch quadcopter with a 3D-printed frame. An open-source flight controller handles stabilization.
- **Leg:** a telescoping carbon-fiber pogo leg with adjustable stiffness.
- **Hop control:** a state machine cycles through descent, touchdown and rebound. A leg-compression switch and the accelerometer spike detect touchdown, then the motors replace the energy lost in the bounce.
- **Steering:** two micro servos at the hip swing the leg on two axes in the air, so foot placement sets the direction of the next hop while the body stays level.
- **Soil sensing:** a foot accelerometer measures how sharply the drone stops, as a proxy for hardness and compaction. Capacitive electrodes on the foot pad read moisture during contact.
- **Mapping:** an overhead camera tracks the drone for the demo, and a laptop dashboard builds a live heatmap. GPS would replace the camera outdoors.

**Goals**

| Tier | Goal |
|---|---|
| Minimum | Stable, repeated hopping in place, piloted manually with automatic hop timing |
| Target | Steered hopping across a soil bed of about 3 × 3 m, with a live map that matches the wet, dry, packed and loose patches |
| Stretch | Autonomous hopping along a path, a measured endurance gain over hovering, and a servo that adjusts spring preload |

TALARIA is a team project for Build18.

## How this board fits in

| TALARIA function | On this board |
|---|---|
| Two-axis hip steering | `SERVO_LEGX` and `SERVO_LEGY` headers |
| Spring preload adjustment (stretch goal) | `SERVO_SPRING` header |
| Foot accelerometer | `I2C_BUS` connector, with `ACCEL_INT` for its interrupt |
| Touchdown detection | `FOOTS_STAT_I` foot input, plus the accelerometer |
| Motor bursts and stabilization | Handled by the flight controller, connected through `FC_UART` |
| Moisture sensing | No dedicated input in v0; a sensor would have to use the I²C bus or a spare GPIO |

## Board overview

| Block | Purpose |
|---|---|
| **Power** | Takes 5 V from USB-C or an external UBEC and regulates it to 3.3 V |
| **ESP32-S3** | Main controller (ESP32-S3-WROOM-1), with native USB and BOOT/RESET buttons |
| **Sensors / foot** | I²C connector with an accelerometer interrupt and a filtered foot-sensor input |
| **Connectors** | Flight-controller UART, a second I²C header and three servo headers |
| **USB protection** | USBLC6-2SC6 ESD protection on the USB data lines and VBUS |

## Power

```
USB-C VBUS ─────────── D1 (B5819W) ──┐
                                     ├── 5V_SYS ── AP2112K-3.3 ── +3V3 (ESP32, sensors)
UBEC (J2) ─ SERVO_5V ─ D2 (B5819W) ──┘
               │
               └── servo headers
```

- **Either source can run the logic.** The two Schottky diodes combine the supplies and stop one from back-feeding the other.
- **Servos run only from the UBEC.** D2 blocks USB power from reaching `SERVO_5V`, so the servos do not move on USB alone.
- **Servo rail:** 220 µF bulk capacitor (C4) plus 10 µF (C5).
- **3.3 V rail:** AP2112K-3.3 LDO, rated for 600 mA. Its enable pin is tied to its input, so it is always on.
- **USB-C:** 5.1 kΩ pull-downs on CC1 and CC2 identify the board as a device that draws power.

## ESP32-S3 pin map

| GPIO | Net | Function |
|---|---|---|
| IO0 | – | BOOT button, 10 kΩ pull-up |
| EN | – | RESET button, 10 kΩ pull-up and 1 µF to ground |
| IO5 | `SERV01PWM` | Servo PWM, through a 220 Ω series resistor |
| IO8 | `SDA` | I²C data, 2.2 kΩ pull-up |
| IO9 | `SCL` | I²C clock, 2.2 kΩ pull-up |
| IO10 | `ACCEL_INT` | Accelerometer interrupt |
| IO11 | `FOOTS_LPF` | Foot-sensor signal, after the filter |
| IO17 | `TRANSX` | UART to flight controller |
| IO18 | `RECIEVEX` | UART from flight controller |
| USB_D+ / USB_D− | `D+` / `D-` | Native USB |

All other GPIOs are unconnected. The schematic marks IO35–IO37 as PSRAM: module variants with octal PSRAM use those pins internally.

### Foot-sensor input

`FOOTS_STAT_I` has a 10 kΩ pull-up to 3.3 V, then passes through a 1 kΩ / 100 nF low-pass filter (cutoff about 1.6 kHz) to IO11. This suits a sensor that pulls the line low.

## Connector pinouts

**I2C_BUS** (sensors / foot, 6-pin)

| Pin | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Signal | +3V3 | SDA | SCL | ACCEL_INT | FOOTS_STAT_I | GND |

**COMP_BUS** (second header on the same I²C bus, 4-pin)

| Pin | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Signal | GND | +3V3 | SDA | SCL |

**FC_UART** (flight controller, 4-pin)

| Pin | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Signal | GND | RECIEVEX (IO18) | TRANSX (IO17) | not connected |

**SERVO_LEGX / SERVO_LEGY / SERVO_SPRING** (3-pin each)

| Pin | 1 | 2 | 3 |
|---|---|---|---|
| Signal | SERV01PWM | SERVO_5V | GND |

**J2, UBEC_IN**: pin 1 = SERVO_5V, pin 2 = GND

> Check the pin order against your servo before plugging it in. Many hobby servos put power in the middle, but signal and ground order still matters.

## Main parts

| Reference | Part | Role |
|---|---|---|
| U1 | ESP32-S3-WROOM-1 | Microcontroller with Wi-Fi and Bluetooth LE ([datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)) |
| V_STEPDOWN | AP2112K-3.3 | 3.3 V, 600 mA LDO ([datasheet](https://www.diodes.com/assets/Datasheets/AP2112.pdf)) |
| ESD | USBLC6-2SC6 | USB ESD protection ([datasheet](https://www.st.com/resource/en/datasheet/usblc6-2.pdf)) |
| D1, D2 | B5819W | Schottky diodes combining the two supplies |
| J1 | USB-C receptacle, 16-pin, USB 2.0 | Power and data |

## Known issues

To resolve before PCB layout:

- [ ] **All three servos share one PWM signal** (`SERV01PWM`, IO5), so they cannot be controlled separately. Two-axis leg steering will not work until this is fixed. Independent control needs one GPIO per servo.
- [ ] **Footprints are missing or wrong.** Many parts have none, and several have placeholders that do not match the part. For example, some capacitors use SOT-23-5 or SOIC-8, R4 and R5 use LQFP-100, and the servo headers use a WDFN-10 chip package.
- [ ] **Annotation is incomplete.** Several parts have no reference number (`R?`-style names such as `2.2k?`).
- [ ] **ERC reports 28 errors and 3 warnings.** 26 errors are unused ESP32 pins without no-connect flags. The other 2 are power inputs without a `PWR_FLAG`.
- [ ] **The PCB layout is empty.**

## References

- Bai et al., "An agile monopedal hopping quadcopter with synergistic hybrid locomotion," *Science Robotics* (2024). The inspiration for TALARIA.
- Raibert, Chepponis & Brown, "Experiments in Balance With a 3D One-Legged Hopping Machine," *IJRR* (1984). The basis for the foot-placement control.

## Repository layout

| Path | Contents |
|---|---|
| `TALARIA Companion Board.kicad_pro` | KiCad project; open this one |
| `TALARIA Companion Board.kicad_sch` | Schematic |
| `TALARIA Companion Board.kicad_pcb` | PCB, currently empty |
| `Activation_Sensor/` | Separate KiCad project for an activation sensor, currently an empty placeholder |
| `docs/` | Schematic exported as SVG and PDF |

## Opening the project

1. Install [KiCad 10](https://www.kicad.org/download/) or later. Older versions cannot open these files.
2. Clone or download this repository.
3. Open `TALARIA Companion Board.kicad_pro`.

To regenerate the exports after changing the schematic:

```sh
kicad-cli sch export pdf -o docs/schematic.pdf "TALARIA Companion Board.kicad_sch"
kicad-cli sch export svg -o docs "TALARIA Companion Board.kicad_sch"
```

The SVG command names its output after the schematic, so rename it to `docs/schematic.svg`.
