# MCU-Free Closed-Loop DC Motor Speed & Position Control PCB

Hardwired analog and digital logic DC motor speed and position control hardware designed in **KiCad** without any microcontroller (no Arduino, PIC, or firmware). Engineered for single-layer (`B.Cu`) workshop fabrication using toner-transfer printing, chemical etching, and through-hole soldering.

> **Kısa Türkçe Özet:** Herhangi bir mikrodenetleyici kullanmadan yalnızca lojik entegreler ve analog/güç bileşenleriyle (`NE555`, `CD4013`, `74LS193`, `74LS85`, `74LS00/08`, `L298N/L293D`, `LM7805`) tasarlanmış tek katmanlı (`B.Cu`) DC motor hız ve konum kontrol PCB tasarım dosyaları, Gerber imalat çıktıları ve malzeme listesi (`docs/BOM.csv`).

---

## System Architecture

```text
[10k Pot (RV1)] --> [NE555 Astable PWM (~1.3 kHz, 10-90% Duty)] ------------+
                                                                            |
[Quadrature Encoder A/B] --> [CD4013 Direction] --> [74LS00 Clock Gating]   v
                                                          |           [74LS08 AND Stop Gate]
                                                          v                 |
[4-Bit DIP Target (A0..A3)] --> [74LS85 4-Bit Comparator] <-- [74LS193 Up/Down Counter (B0..B3)]
                                       |                                    |
                          (A > B: FWD / A < B: REV)                    (MOTOR_ENA)
                                       +---------------> [L298N H-Bridge] <-+
                                                               |
                                                         [DC Motor]
```

---

## Hardware Previews

### Schematic Overview
![Schematic Overview](docs/images/schematic_overview.png)

### Single-Layer Bottom Copper PCB Layout (`190 mm × 130 mm`)
![Single-Layer PCB Layout](docs/images/pcb_bottom_copper.png)

---

## Repository Structure

```text
mcu-free-dc-motor-control-pcb/
├── hardware/
│   ├── encoder_position_speed_control/   # Full KiCad project + Gerber/drill manufacturing set
│   │   ├── konum_kontrol.kicad_pro
│   │   ├── konum_kontrol.kicad_sch
│   │   ├── konum_kontrol.kicad_pcb
│   │   └── Gerber/                       # RS-274X Gerbers + Excellon drill (.drl)
│   └── pwm_counter_display_variant/      # Secondary KiCad variant (NE555P + L293D + CD4518/4511/40106 + 7-seg)
│       ├── dc_motor_kontrol.kicad_pro
│       ├── dc_motor_kontrol.kicad_sch
│       └── dc_motor_kontrol.kicad_pcb
└── docs/
    ├── BOM.csv                           # Extracted component list (reference, value, THT footprint)
    └── images/                           # High-resolution schematic and PCB layout renders
```

---

## Circuit Blocks & Key Design Parameters

1. **PWM Speed Control (`NE555`):** Astable multivibrator with diode-steered charge/discharge (`1N4148` + `10k` potentiometer), holding frequency near `~1.3 kHz` while varying duty cycle between `10%` and `90%`.
2. **Quadrature Direction Sensing (`CD4013`):** Encoder Phase A drives `CLK` and Phase B drives `D` on a D-flip-flop to latch forward (`Q=1`) vs. reverse (`Q=0`) direction.
3. **Position Tracking & Target Comparison (`74LS00`, `74LS193`, `74LS85`):** NAND gates steer encoder pulses into `COUNT_UP` or `COUNT_DOWN` on a 4-bit synchronous up/down counter (with hardware home/reset push button). A 4-bit magnitude comparator compares the DIP-switch target against current position (`A > B` forward, `A < B` reverse, `A = B` stop).
4. **H-Bridge Stop Gating & Power Protection (`74LS08`, `L298N/L293D`, `LM7805`):** Motor enable is gated as `MOTOR_ENA = PWM AND NOT(A = B)`, stopping the motor immediately at target without software delay. Power rails include `LM7805` regulation, `1N4007` reverse-polarity protection, `1N5819` Schottky flyback diodes, and `100nF` local decoupling capacitors.

---

## Single-Layer PCB & DRC Specifications

| Parameter | Specification |
|---|---|
| Copper Layer | Single-layer Bottom Copper (`B.Cu`) only — zero top-layer traces |
| Board Dimensions | `190 mm × 130 mm` (`Edge.Cuts`) |
| Power Trace Width | `1.0 mm` (`+12V`, `+5V`, `GND`, `MOTOR_OUT1/2`) |
| Signal Trace Width | `0.5 mm` (PWM, encoder, counter, comparator logic) |
| Component Package | 100% Through-Hole (`DIP-8/14/16`, `Multiwatt-15`, `TO-220`) |
| Single-Layer Jumpers | `3 × 0 Ω` jumpers (`JMP1`–`JMP3`) |
| Mounting Holes | `4 × M3` (`3.2 mm` drill, `6.0 mm` pad) |

---

## Bench Fabrication & Verification Steps

1. Mirror-printed bottom copper artwork on glossy paper and transferred toner onto cleaned copper-clad FR4.
2. Etched exposed copper in an `HCl + H2O2` bath, rinsed, inspected trace continuity under light, and drilled through-hole pads.
3. Populated IC sockets, protection diodes, decoupling capacitors, and driver stage; verified `5V` rail regulation, continuity, and absence of shorts with a bench multimeter before energizing the motor stage.
4. Verified forward/reverse tracking and stable stop behavior on reaching target state.
