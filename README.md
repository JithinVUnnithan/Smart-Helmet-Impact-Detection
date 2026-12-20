# Smart Helmet Impact Detection

A real-time helmet impact detection system built with an **MPU6050** 3-axis accelerometer, an **STM32 NUCLEO-F446RE** microcontroller, and a **five-tap symmetric FIR low-pass filter**. The system calibrates sensor offsets at startup, filters raw acceleration data at ~100 Hz, confirms impacts using consecutive-sample thresholding, triggers a non-blocking 5-second buzzer alert, and streams live telemetry over UART to a Python/PC monitoring interface.

## Overview

Raw accelerometer measurements from a helmet contain sensor bias, vibration, noise, and normal motion. A direct threshold on unfiltered data can trigger false positives, while heavy smoothing can attenuate and delay brief impacts. This project implements a lightweight, inspectable DSP pipeline on the STM32:

1. **Stationary Offset Calibration:** Averages 500 resting samples to remove X/Y/Z axis bias (assuming Z points up at +1 g).
2. **Five-Tap FIR Low-Pass Filtering:** Independently smooths each axis to suppress transient noise and vibration.
3. **Impact Confirmation Rule:** Computes the filtered acceleration magnitude and requires it to exceed **2.5 g** for **2 consecutive samples** (~20 ms).
4. **Non-Blocking Alerting:** Sounds a buzzer for **5000 ms** using `HAL_GetTick()` without stalling sampling or serial streaming.
5. **Live Telemetry:** Transmits raw magnitude, filtered magnitude, and impact flag over USART2 (`115200` baud, `8-N-1`) for real-time plotting.

## Key Features

- **Real-Time Embedded DSP:** ~100 Hz sampling loop running on STM32 NUCLEO-F446RE.
- **Automatic Gravity & Offset Calibration:** 500-sample startup calibration (5 ms spacing) with `WHO_AM_I` verification (`0x68`).
- **Symmetric FIR Filter:** Unity DC gain filter (`0.1, 0.2, 0.4, 0.2, 0.1`) applied per axis before magnitude calculation.
- **False-Trigger Reduction:** Two-sample consecutive confirmation avoids single-sample noise spikes.
- **Non-Blocking Buzzer Timing:** Keeps sampling and UART telemetry active throughout the 5 s alert.
- **Live PC Monitoring:** Streams CSV records (`raw_magnitude,filtered_magnitude,impact_flag`) to Python (`pySerial` / `Matplotlib`) for real-time time-domain and FFT visualization.

## Hardware & Peripheral Configuration

| Component / Peripheral | Role / Setting |
| :--- | :--- |
| **STM32 NUCLEO-F446RE** | Acquisition, calibration, FIR filtering, impact detection, UART output |
| **MPU6050** | 3-axis MEMS accelerometer (I²C address `0x68`, `AD0` low) |
| **Buzzer** | Audible 5 s alert on confirmed impact |
| **USB Cable (ST-LINK)** | Power, flashing, and Virtual COM Port UART |
| **I²C1** | 100 kHz standard mode |
| **USART2** | `115200` baud, 8-N-1, no flow control |
| **Accelerometer Range** | ±2 g (`ACCEL_CONFIG = 0`), `16384 LSB/g` |
| **Sampling Interval** | `10 ms` (~100 Hz nominal) |

## Signal Processing Pipeline

### 1. Calibration & Unit Conversion
- Read `WHO_AM_I` (expects `0x68`), wake sensor (`PWR_MGMT_1 = 0`), set range to ±2 g.
- Average **500** stationary samples spaced **5 ms** apart:
  - `offset_x = mean_x`
  - `offset_y = mean_y`
  - `offset_z = mean_z - 16384` (for +Z up at rest)
- Convert each sample to *g*:
  $$A = \frac{\text{raw} - \text{offset}}{16384.0}$$

### 2. Five-Tap FIR Low-Pass Filter
Applied independently to the X, Y, and Z axes:
$$y[n] = 0.1x[n] + 0.2x[n-1] + 0.4x[n-2] + 0.2x[n-3] + 0.1x[n-4]$$
- Coefficients sum to `1.0` (unity DC gain).

### 3. Magnitude & Impact Rule
$$\text{magnitude\_g} = \sqrt{f_x^2 + f_y^2 + f_z^2}$$
- **Threshold:** `2.5 g` on filtered magnitude
- **Confirmation:** `2` consecutive samples (~20 ms at 10 ms spacing)
- **Alert Duration:** `5000 ms` non-blocking via `HAL_GetTick()`

### 4. UART Data Format
Sent at `115200` baud (`8-N-1`) over the ST-LINK Virtual COM Port:
```text
raw_magnitude,filtered_magnitude,impact_flag
