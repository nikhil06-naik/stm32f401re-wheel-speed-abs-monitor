# STM32F401RE Automotive Wheel Speed, Odometer & ABS Monitoring System

**Name:** Nikhil  
**USN:** 1GA25EC095  
**Target MCU:** STM32F401RE (LQFP64, Internal HSI 16 MHz)  
**Tools:** STM32CubeIDE 1.19.0, Proteus 8.17 Professional  

## Overview

This project implements an automotive wheel-speed, odometer, and basic ABS (wheel-lock) monitoring prototype using STM32 hardware timers and counters on the `STM32F401RE` microcontroller in Proteus 8:

- **Input Capture (`TIM3_CH1` on `PA6`):** Measures pulse period at `100 kHz` (`10 us/tick`, `PSC = 159`) to calculate wheel RPM and vehicle speed (`km/h`).
- **External Pulse Counter (`TIM2_ETR` on `PA0`):** Counts rising edges in 32-bit External Clock Mode 2 for odometer distance (`km`), with interrupt-count fallback for Proteus simulation.
- **Motor PWM (`TIM1_CH2` on `PA9`):** Generates `16 kHz` / `70%` duty PWM driving a DC motor through an `L298` dual H-bridge (`PA8 = HIGH`, `PA10 = LOW`).
- **ABS Wheel-Lock & Stop Logic (`100 ms` update loop):** Detects sudden pulse loss (`> 250 ms`) while moving above `20 km/h`, triggers **`ABS WARNING! / WHEEL LOCK DET.`**, and turns ON the red LED (`PC0`) and buzzer (`PC1`). Displays `STATUS: STOP` when stopped for `> 1 s`.

![Test 1 Steady 250 Hz showing 42.4 km/h](screenshots/test1_normal_250hz.png)

## Components & Proteus 8 Wiring

| Subsystem | `STM32F401RE` Pin (LQFP64) | Proteus 8 Component / Connection |
|---|---|---|
| Wheel Pulse Input | `PA0` (Pin 14, `TIM2_ETR`) & `PA6` (Pin 22, `TIM3_CH1`) | `DCLOCK` (`250Hz` / `500Hz`) -> `SW2` (`SW-SPST`) -> `PA0` & `PA6` + `R2` (`10k`) pull-down to `GND` |
| Motor Driver (`U2 = L298`) | `PA9` (42, `TIM1_CH2`), `PA8` (41), `PA10` (43) | `PA9 -> ENA (6)`, `PA8 -> IN1 (5)`, `PA10 -> IN2 (7)`; `VCC (9) -> V3 (5V)`, `VS (4) -> V2 (12V)`; `OUT1/OUT2 -> MOTOR` |
| 16x2 LCD (`LCD1 = LM016L`) | `PB0` (26), `PB1` (27), `PB12-PB15` (33-36) | `PB0 -> RS (4)`, `PB1 -> E (6)`, `PB12-PB15 -> D4-D7 (11-14)`; `VSS/VEE/RW -> GND`; `VDD -> V1 (5V)` |
| ABS Warning LED | `PC0` (Pin 8, `GPIO_Output`) | `R1` (`220 Ohm`) -> `D1` (`LED-RED`) -> `GND` |
| ABS Alert Buzzer | `PC1` (Pin 9, `GPIO_Output`) | `BUZ1` (`BUZZER`, `Operating Voltage = 2V`) -> `GND` |

## Calculations (PPR = 20, Wheel Diameter = 0.30 m)

- **Wheel circumference:** `C = pi * D = 3.1416 * 0.30 = 0.9425 m`
- **Wheel RPM:** `RPM = (f * 60) / PPR`
  - At `f = 250 Hz`: `RPM = (250 * 60) / 20 = 750 RPM`
  - At `f = 500 Hz`: `RPM = (500 * 60) / 20 = 1500 RPM`
- **Vehicle Speed:** `V (km/h) = (RPM * C * 60) / 1000`
  - At `250 Hz`: `V = (750 * 0.9425 * 60) / 1000 = 42.4 km/h`
  - At `500 Hz`: `V = (1500 * 0.9425 * 60) / 1000 = 84.8 km/h`
- **Odometer Distance:** `D (km) = (N * C) / (PPR * 1000)` (`0.047125 m` per pulse)

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── cubeide/                       # Importable STM32CubeIDE project (count)
│   ├── .project / .cproject       # Eclipse CDT config (-O ihex enabled in Debug)
│   ├── count.ioc                  # CubeMX config (STM32F401RET6, HSI 16 MHz, TIM1/2/3, GPIO)
│   ├── Core/                      # main.c (TIM3 IC, TIM2 counter, ABS logic, 4-bit LCD)
│   └── Debug/count.hex            # Prebuilt Intel HEX ready for Proteus
├── proteus/
│   └── wheel_speed_abs.pdsprj     # Proteus 8.17 schematic
└── screenshots/                   # Live Proteus captures for all 5 test cases
```

## How to Run

### Option A: Quick Simulation in Proteus 8 (Prebuilt `.hex`)

1. Open `proteus/wheel_speed_abs.pdsprj` in Proteus 8 Professional (saved in v8.17; if on an older version, wire from the table above).
2. Double-click `U1` (`STM32F401RE`), click the folder icon next to **Program File**, and select `cubeide/Debug/count.hex` from your cloned folder.
   - *Note:* The `.pdsprj` stores the original local workspace path, so repointing `Program File` is required on a new PC. Leave `External Crystal Frequency` at default (`8M`) and `Forced HCLK` at `0` (firmware uses the internal 16 MHz HSI).
3. Press **Play** and test each scenario:
   - **Normal (`250Hz`, `SW2` closed):** Displays `V:  42.4 km/h` and accumulating `D: 0.xxx km`.
   - **High Speed (`500Hz`, `SW2` closed):** Displays `V:  84.8 km/h` and faster odometer growth.
   - **ABS Wheel Lock (open `SW2` while moving `> 20 km/h`):** Displays `ABS WARNING! / WHEEL LOCK DET.`, `D1` red LED ON, `BUZ1` active.
   - **Normal Stop (start with `SW2` open `> 1 s`):** Displays `V:   0.0 km/h / STATUS: STOP`, alerts OFF.

### Option B: Rebuild Firmware from Source in STM32CubeIDE

1. In STM32CubeIDE (1.19.0+), click **File -> Open Projects from File System...** and select `cubeide/` (imports as `count`).
2. Open `count.ioc` and run **Project -> Generate Code** (`Alt+K`) to regenerate the omitted `Drivers/` folder (`STM32Cube FW_F4 V1.28.3`). All custom firmware is inside `USER CODE` blocks and stays intact.
3. Ensure the **Debug** build configuration is active (`-O ihex` is already enabled in Debug) and press **Ctrl+B** to regenerate `cubeide/Debug/count.hex`.

## Verified Test Results

| Test | Input Condition | Expected Result | Observed LCD Output | LED (`PC0`) / Buzzer (`PC1`) |
|---|---|---|---|---|
| 1 | Steady `250 Hz`, `SW2` closed | Accurate speed & odometer | `V:  42.4 km/h` / `D:  0.199 km` | OFF / OFF |
| 2 | High rate `500 Hz`, `SW2` closed | Higher speed (`> 60 km/h`) | `V:  84.8 km/h` / `D:  0.039 km` | OFF / OFF |
| 3 | No pulses (`SW2` open `> 1 s`) | `0.0 km/h`, STOP status | `V:   0.0 km/h` / `STATUS: STOP` | OFF / OFF |
| 4 | Sudden pulse drop at `84.8 km/h` | ABS Warning + LED & Buzzer | `ABS WARNING!` / `WHEEL LOCK DET.` | ON / ON |
| 5 | Continuous run at `500 Hz` | Smooth odometer accumulation | `D` advances steadily (`0.039 km` at `2.05 s`) | OFF / OFF |

| Test 2 & 5: High Speed (`500 Hz`) & Odometer | Test 3: Normal STOP (`SW2` Open `> 1 s`) |
|---|---|
| ![Test 2 High Speed 500 Hz](screenshots/test2_high_speed_500hz.png) | ![Test 3 Stop](screenshots/test3_stop_no_pulse.png) |

| Test 4: ABS Wheel Lock (`SW2` Opened at `84.8 km/h`) | Complete Proteus 8 Circuit Schematic |
|---|---|
| ![Test 4 ABS Wheel Lock](screenshots/test4_abs_wheel_lock.png) | ![Proteus 8 Circuit Schematic](screenshots/circuit_diagram.png) |

## Troubleshooting

- **"Program File not found" in Proteus:** Double-click `U1` and repoint **Program File** to `cubeide/Debug/count.hex`.
- **`stm32f4xx_hal.h: No such file or directory` in CubeIDE:** `Drivers/` is excluded by `.gitignore`. Open `count.ioc` and run **Generate Code** (`Alt+K`) before building.
- **Buzzer does not activate during ABS alert:** Double-click `BUZ1` and verify `Operating Voltage` is `2V` (the default `12V` does not trigger from a `3.3 V` GPIO pin).
- **Speed jumps or misses STOP when `SW2` opens:** Verify `R2` (`10k`) is connected between the `PA0/PA6` node and `GND` so the line pulls cleanly LOW when `SW2` opens.
