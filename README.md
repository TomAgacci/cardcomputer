# cardcomputer
A literal credit card size cell phone system with an OS template and concept instructions for retail.

# Nano64 ZC-CARD v0.2
## Modern Analog TV Notebook Influence
## Card Computer, for use with wireless adaption.

Project: N64-ZC328-VITS. Experimental engineering concept, not a validated product or payment card.

The card itself combines distributed capacitance, low-power computation, optical display, contactless energy and vibration-based touch. The strict final enclosure is **85.60 × 53.98 × 0.76 mm**. Preserve Nano64, Zero Circle Math, PlusMinus, PCF and PULSE architecture. Develop and validate each circuit independently before integration.

## Architecture

| Module | Purpose |
|---|---|
| NANO328-M / NANO328-LP | Restricted AVR MCU |
| ZCM / PM-ZERO | Coordinate routing and energy accounting |
| ZCAP | Modular capacitor storage |
| PULSE-PWR | Timed power domains |
| MAG-WL | Contactless charging and data, no writable stripe |
| COLORHEAD | Optical CRT-like display |
| AHD-IO | External powered analog HD encoding |
| VITS | Vibrational Impulse Touch Surface |
| PCF-ROM | Compiled structural configuration |
| ZTA | Transistor switching array |
| S-SIO2 | Experimental sulfur and silicon dioxide materials |

## Restricted processing

ATmega328P is the reference AVR (32 KB flash, 2 KB SRAM); ATtiny1616 is a candidate (16 KB flash, 2 KB SRAM, hardware events and touch). A custom 2 × 2 mm thinned die is a future target, not an existing verified part. Target 1.8 V core, 125 kHz active clock, 32.768 kHz standby or disabled clock, 0.1% baseline active duty. Permit bounded bursts for interaction; defer work when energy is insufficient. Actual clock configuration and current must be verified. Preserve BASIC, incremental D64 decoding, 4×6 glyphs, palette lookup and Nano64 instruction semantics. Compile PCF and PULSE offline; no full text parser on the card.

ECO: maximum endurance; NORMAL: interactive bursts; AHD: externally powered. Deep sleep is default. Keep state in RAM during retention sleep; checkpoint only when necessary to avoid flash wear.

## Documents

- [Hardware and materials](docs/HARDWARE.md)
- [Power and Zero Circle mathematics](docs/POWER.md)
- [Optical display and VITS](docs/DISPLAY.md)
- [Firmware and formats](docs/FIRMWARE.md)
- [Validation roadmap](docs/BUILD.md)
- [Sources](docs/SOURCES.md)
- [PCF configuration](config/nano64.pcf) and [PULSE pipeline](config/power.pulse)
- [PlusMinus calculator](tools/plusminus.py)

## License

SPDX-License-Identifier: GPL-3.0-only. Intended release under GNU GPL version 3. See LICENSE. Repository owner should confirm copyright ownership and add their chosen copyright notice before publication. Third-party datasheets are linked, not redistributed. No warranty; no fabrication-ready PCB or tested firmware is supplied.

---
# Complete engineering documentation

---
# Hardware and materials

Nominal card area 4620.688 mm²; bounding volume 3511.723 mm³. Origin Z0=(42.80,26.99,0.38) mm. Rounded corners nominal 3.18 mm. Final thickness remains 0.76 mm.

| Layer | mm |
|---|---:|
| Optical cover | .08 |
| Diffusion | .07 |
| Upper copper | .018 |
| Component core | .40 |
| Lower copper | .018 |
| Flexible insulation | .054 |
| Rear cover | .08 |
| Adhesive | .04 |
| Total | .76 |

This is an allocation, not a verified manufactured stack. Side-by-side islands, thinned bare dies and flexible wiring are needed. Do not assume standard packages fit. Candidate thin supercapacitors include Ligna LR20 and SCHURTER SCPA. Four 35 mF cells are hypothetical; verify footprint, voltage, ESR and leakage before selection.

## Preliminary placement (mm, lower-left origin)
| Module | X | Y | W | H |
|---|---:|---:|---:|---:|
| MCU | 65 | 35 | 3 | 3 |
| ROM (if separate) | 70 | 35 | 3 | 3 |
| COLORHEAD | 8 | 24 | 48 | 22 |
| ZCAP-A | 8 | 6 | 23 | 14 |
| ZCAP-B | 34 | 6 | 23 | 14 |
| PULSE-PWR | 62 | 6 | 14 | 14 |
| AHD interface | 64 | 25 | 8 | 8 |

C/D placement remains unresolved. Perimeter coil requires keepout from conductive planes and touch electrodes. Continuous metal planes can degrade inductive coupling.

## Functional schematic (not pin-verified)
```
MAG-WL coil -> rectifier -> current-limited charger -> ZCAP bus
ZCAP bus -> overvoltage/undervoltage protection -> regulator -> 1.8V MCU
ZCAP bus -> switched optical supply -> resistor -> LED -> MOSFET -> GND
ZCAP bus -> switched VITS actuator and sensing front end
MCU -> PWM / gate control / ADC / dock data
AHD encoder -> external power and compatible video receiver
```
Use local decoupling (initial 100 nF near MCU plus bulk as needed). BQ25570 is a reference energy harvester, not a guaranteed thickness or budget fit. Its typical 488 nA quiescent current alone can exceed the most ambitious standby budget.

## LED and Zener
```
Current-limited VLED ---- R1 ---- LED ---- Q1 ---- GND
                   |                              |
                   +---- reverse-rated Zener -----+
MCU PWM ---- gate resistor ---- Q1 gate
```
Select clamp rating and upstream current limit so Zener dissipation stays within ratings; use a proper regulator for normal operation. Ordinary LEDs are not Zeners. At 3.3 V and assumed red LED Vf=1.8 V, R=30k,15k,6k,3k,1.5k ohms gives 50,100,250,500,1000 µA respectively. Verify MOSFET at actual gate voltage.

## Materials
Sulfur: experimental insulating composite or researched electrochemical material; not an independent charge source. SiO2: dielectric (relative permittivity about 3.9), not a conductive resistor. Silicone polymer: encapsulation, distinct from silicon dioxide. Copper: conductors. Graphite/carbon ink: candidate printed resistors. Activated carbon: supercapacitor electrodes in engineered cells. Polyimide: flex substrate. Barium titanate: higher-permittivity candidate. PVDF: vibration sensing. Do not fabricate reactive battery chemistry in an unvalidated sealed card; use rated commercial storage. Measure material coupons independently for resistivity, leakage, breakdown, adhesion, bending and aging. Resistors dissipate energy; conversion requires switching and storage elements. Energy recovery cannot produce net energy.

---
# Power and Zero Circle Math

Proposed ZCM convention: positive energy enters a module, negative energy leaves, zero is the reference. Standard physical constraints remain authoritative.

- Kirchhoff balance: sum(Iin) - sum(Iout) = 0.
- Energy: delta E = Ein - Eused - Eloss.
- Trace resistance: R = rho L/(w t).
- Parallel capacitance: Ctotal = sum(Ci).
- Flat capacitor: C = epsilon0 epsilon_r A/d.
- Usable energy: E = 0.5 C (Vhigh² - Vlow²) eta.
- Runtime: t = E/Paverage.
- Duty: Iavg = Iactive D + Isleep (1-D).
- Chip power density: VI/area; smaller area does not imply less power.

For ideal full-card SiO2 plates: 100 µm gives 1.60 nF; 10 µm 15.95 nF; 1 µm 159.55 nF; 100 nm 1.595 µF. Real area and defects reduce feasibility. Distributed capacitance is not a substitute for supercapacitors.

## Runtime model
2.7 V high, 1.8 V cutoff, 85% efficiency. Capacitor rating must permit these voltages. Actual regulator dropout may require higher cutoff. All powers are equivalent load-side averages; include leakage and conversion overhead consistently without double counting. No measured data.

| Load | 35 mF | 140 mF | 500 mF | 1 F |
|---|---:|---:|---:|---:|
| 0.1 µW | 167.3 h | 669.4 h | 2391 h | 4781 h |
| 0.5 µW | 33.47 h | 133.9 h | 478.1 h | 956.3 h |
| 1 µW | 16.73 h | 66.94 h | 239.1 h | 478.1 h |
| 5 µW | 3.347 h | 13.39 h | 47.81 h | 95.63 h |
| 10 µW | 1.673 h | 6.694 h | 23.91 h | 47.81 h |
| 100 µW | 0.1673 h | 0.6694 h | 2.391 h | 4.781 h |
| 500 µW | 0.03347 h | 0.1339 h | 0.4781 h | 0.9563 h |
| 1000 µW | 0.01673 h | 0.06694 h | 0.2391 h | 0.4781 h |
| 10000 µW | 0.001673 h | 0.006694 h | 0.02391 h | 0.04781 h |
| 100000 µW | 0.0001673 h | 0.0006694 h | 0.002391 h | 0.004781 h |

140 mF gives 0.240975 J usable. 30 days requires <=92.97 nW equivalent total average; 7 days <=398.44 nW. These are ambitious goals, not expected verified endurance. Use external harvesting or larger validated storage if necessary. At 200 µA active and 0.1 µA sleep, 0.1% duty yields 0.2999 µA, or 0.53982 µW at 1.8 V before other loads. Lower clock alone does not guarantee lower energy per operation; compare race-to-sleep.

Modes Z0 sleep (0.18 µW target), Z1 event monitor (0.5 µW), Z2 memory (5 µW average), Z3 calculation (20 µW active), Z4 optical (500 µW active), Z5 VITS (measure joules/event), Z6 AHD external. All illustrative targets. Measure charge leakage independently and use duty-limited energy scheduler. Reserve enough energy for brownout checkpoint. MAG-WL replenishes energy from external inductive field, not a perpetual loop.

---
# COLORHEAD, AHD and VITS

COLORHEAD is a proposed optical illusion of analog CRT: edge micro LEDs, optical waveguides, reflective backing, scanline texture, short brightness pulses, glyph rendering and moving-dot effects. Use a reflective bistable surface for static text so continuous LED power is unnecessary. A waveguide alone cannot create an independently addressable display; validate the actual optical switching mechanism and thickness.

Framebuffer sizes: 32×48 monochrome 192 B; 64×48 384 B; 64×64 512 B; 128×64 1024 B; 64×64 four-bit color 2048 B; 720p 16-bit 1,843,200 B. Nano64 sends compact commands to a separately powered graphics controller/AHD encoder (Nextchip reference). AHD is a video transport, not a power source or direct MCU display bus. Dock power and video connections require compatible interface design.

## VITS: Vibrational Impulse Touch Surface

Use timed step-like pulses rather than a thick rotating stepper. Candidate piezo film actuator, four sensors at corners, protected analog sensing front end, baseline calibration, touch-triggered scan, then sleep. A passive tap or low-power capacitive wake detector can initiate active vibration; otherwise held touch may be missed. Avoid continuous vibration.

Let S1=top left, S2=top right, S3=bottom left, S4=bottom right, calibrated nonnegative proximity responses. X=((S2+S4)-(S1+S3))/sum(S); Y=((S1+S2)-(S3+S4))/sum(S). Reject near-zero denominator. These normalized estimates are not a validated acoustic localization model. Fit a calibration map across a grid; test damping, grip, temperature and false triggers. Measure actuator energy and sensing overhead. Piezo drive voltage and protection must match the selected film.

---
# PCF/PULSE firmware

Proposed formats, not existing standards. PCF is structural configuration compiled offline; PULSE is a compact instruction pipeline. Four-byte instruction: opcode, module, value low, value high. Little endian. Define value units per opcode in a future version; reject unknown instructions and invalid lengths. Runtime must validate bounds, energy and hardware state.

| Opcode | Meaning |
|---|---|
| 00 | NOP |
| 01 | Charge measurement |
| 02 | Enable transistor |
| 03 | Disable transistor |
| 04 | LED pulse |
| 05 | VITS excitation |
| 06 | VITS measurement |
| 07 | Color update |
| 08 | AHD command |
| 09 | Energy balance |
| 0A | Capacitor selection |
| 0B | Sleep |
| FF | End |

Scheduler: sleep -> wake event -> check energy -> load compiled PCF -> bounded batch -> update changed display only -> checkpoint if needed -> disable loads -> sleep. 64 instructions per batch is a cap, not a timing guarantee; at 125 kHz, 1 ms is only 125 clock cycles, so enforce both elapsed time and instruction cap. Keep drivers interruptible. Allow staged BASIC/D64 work and dock-assisted conversion. This package does not implement the original Nano64 VM or flashable firmware; compatibility remains a requirement.

## config/nano64.pcf
```ini
[PCF]
VERSION=0.2
ARCHITECTURE=NANO64
PROCESSOR=NANO328-LP
ENDIAN=LITTLE
[GEOMETRY]
WIDTH_MM=85.60
HEIGHT_MM=53.98
THICKNESS_MM=0.76
[ZERO_CIRCLE]
ORIGIN_X=42.80
ORIGIN_Y=26.99
ORIGIN_Z=0.38
REFERENCE=GND
[MEMORY]
FLASH_BYTES=16384
SRAM_BYTES=2048
FRAMEBUFFER_BYTES=192
[POWER]
ENGINE=PLUSMINUS
STORAGE=ZCAP
PIPELINE=power.pulse
VCORE_MV=1800
[DISPLAY]
ENGINE=COLORHEAD
WIDTH=32
HEIGHT=48
COLOR_BITS=1
PERSISTENCE=OPTICAL
[TOUCH]
ENGINE=VITS
SENSORS=4
ACTUATORS=1
MODE=HYBRID
[MAGNETIC]
ENGINE=MAG-WL
CHARGING=ENABLED
DATA=ENABLED
[VIDEO]
STANDARD=AHD
ENCODER=EXTERNAL
RESOLUTION=720P
OVERLAY=NANO64
[MATERIALS]
CONDUCTOR=COPPER
DIELECTRIC=SIO2
EXPERIMENTAL=SULFUR
SUBSTRATE=POLYIMIDE
```

## config/power.pulse
```ini
[PULSE]
VERSION=0.2
ENGINE=NANO64
MODE=RESTRICTED_POWER
[PROCESSOR]
CLOCK_ACTIVE_HZ=125000
CLOCK_IDLE_HZ=32768
VCORE_MV=1800
MAX_ACTIVE_US_PER_SECOND=1000
MAX_INSTRUCTIONS_PER_BATCH=64
[ENERGY]
STORAGE_MF=140
CHARGE_MAX_MV=2700
CUTOFF_MV=1800
TARGET_AVERAGE_NW=1000
[DISPLAY]
MODE=ON_DEMAND
CONTINUOUS_REFRESH=FALSE
LED_CURRENT_UA=50
LED_DUTY_LIMIT_PPM=1000
PERSISTENT_SURFACE=TRUE
[VITS]
MODE=EVENT_TRIGGERED
CONTINUOUS_VIBRATION=FALSE
SENSOR_SLEEP=TRUE
[AHD]
ENCODER=EXTERNAL
POWER=EXTERNAL
[PIPELINE]
00=SLEEP
01=WAIT_EVENT
02=CHECK_ENERGY
03=READ_PCF
04=EXECUTE_LIMITED_BATCH
05=UPDATE_IF_CHANGED
06=SAVE_REQUIRED_STATE
07=DISABLE_UNUSED_MODULES
08=SLEEP
```

---
# Validation roadmap

1. Implement PCF/PULSE compiler and VM compatibility tests.
2. AVR bench prototype: measure active/sleep current, clocks and wake overhead.
3. Rated capacitor board: verify leakage, ESR, charge limits and brownout behavior.
4. LED and Zener circuit: verify current, reverse protection and switching.
5. VITS coupon: calibrate four-point response and energy/event.
6. MAG-WL: verify charging, coupling and data on a non-payment prototype.
7. AHD dock: verify externally powered video and command interface.
8. Flex PCB: verify routing, insulation and RF coexistence.
9. Sulfur/SiO2 material coupons: independent measurements, no unvalidated battery chemistry.
10. Embedded die integration: verify 0.76 mm stack, bending, thermal behavior and endurance.

Target 30 days standby and 7 days light use, not demonstrated. Open decisions: moving dot versus matrix; sulfur dielectric versus resistive composite versus professionally developed electrochemical storage; VITS trigger; original Nano64 compatibility details; eventual on-card versus dock AHD. Preserve strict thickness in final design; bench prototypes need not meet thickness. No Gerbers or manufacturing netlist are supplied.

---
# References

- Microchip ATtiny1616: https://www.microchip.com/en-us/product/ATTINY1616
- ATtiny1614/1616/1617 datasheet: https://www.microchip.com/content/dam/mchp/documents/MCU08/ProductDocuments/DataSheets/ATtiny1614-16-17-DataSheet-DS40002204A.pdf
- ATmega328/P datasheet summary: https://datasheets.b-cdn.net/files/ATMEGA328-MU-Microchip-datasheet-68295846.pdf
- ID-1 dimensions: https://www.rfidcard.com/iso-iec-7810-card-size-guide-id-1-id-2-id-3-dimensions-explained/
- TI BQ25570: https://www.ti.com/product/BQ25570
- Ligna thin capacitors: https://www.lignaenergy.com/lr20-the-only-pouch-supercapacitor-in-its-class/
- SCHURTER: https://www.schurter.com/en
- Nextchip AHD: https://www.nextchip.com/en/ahd/ahd.php?idx=5
- Piezo touch research: https://pmc.ncbi.nlm.nih.gov/articles/PMC12526880/
- Thin haptic research: https://www.nature.com/articles/s43246-025-00817-z
- Dielectric constants: https://en.wikipedia.org/wiki/Relative_permittivity
- Reverse breakdown: https://eng.libretexts.org/Bookshelves/Electrical_Engineering/Electronics/Introduction_to_Physical_Electronics_(Wilson)/01%3A_Conductors_Semiconductors_and_Diodes/1.10%3A_Reverse_Biased_Breakdown
- GPLv3: https://www.gnu.org/licenses/gpl-3.0.html
