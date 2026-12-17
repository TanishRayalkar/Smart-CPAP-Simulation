# Smart CPAP Simulation (ESP32 DevKitC • Proteus 8 Style)

An interactive, browser-based **hardware & pneumatic digital twin** of a low-cost Smart CPAP (Continuous Positive Airway Pressure) system for sleep apnea monitoring and closed-loop pressure regulation. Built as a single-file HTML/CSS/JS schematic simulator modeled after **Proteus 8 Professional**, combining orthogonal circuit routing, a 100 Hz pneumatic physics engine, a discrete PID controller, SpO₂-driven Auto-CPAP titration, a true 128×64 pixel SSD1306 OLED display, real-time Web Audio feedback, and CSV data logging[cite: 3, 5, 6].

### Live Demo
**https://tanishrayalkar.github.io/Smart-CPAP-Simulation/**

---

## ⚠️ Disclaimer
This project is an **academic engineering prototype and simulation** designed solely for educational demonstration and benchtop test-lung validation. It lacks medical regulatory certification (e.g., ISO 80601-2-70) and must **never** be used on a live human subject[cite: 5].

---

## Project Objectives
1. **Low-Cost Smart CPAP Prototype:** Integrate an ESP32 DevKitC (38-pin), BLDC blower, differential/gauge pressure sensors, pulse oximetry, OLED UI, and MicroSD logging into an affordable embedded architecture[cite: 5, 6].
2. **Closed-Loop Pressure Regulation:** Hold stable positive airway pressure (`4–20 cmH₂O`) using a **100 Hz discrete PID controller** with integral anti-windup and feed-forward compensation[cite: 3, 5].
3. **Respiratory Airflow & Parameter Estimation:** Separate intentional mask exhaust leak from patient breathing flow via a moving-average baseline filter to estimate **Respiratory Rate (RR)**, **Tidal Volume (VT)**, and **Apnea / Hypopnea** events[cite: 3, 5].
4. **Real-Time Monitoring & Data Logging:** Provide live telemetry via an enlarged **SSD1306 OLED inspector**, a **115200-baud Virtual Terminal**, a **4-channel Oscilloscope / Waveform Plotter**, and an exportable **MicroSD CSV logger**[cite: 3, 5].

---

## Key Simulation Features

### 1. Interactive Proteus-Style Schematic Capture
- **33 Realistic PCB & Pneumatic Components** arranged on an orthogonal Manhattan bus grid (`+24V`, `+5V`, `+3.3V EXT`, and `COMMON GND` rails)[cite: 3].
- **Pan, Zoom & Locate:** Scroll to zoom, drag the canvas to pan, drag any component to reposition it (wires stay dynamically attached), or click any part in the left **DEVICES** list to zoom directly to it[cite: 3].
- **Net Highlighting:** Hover over any wire, pneumatic tube, or component pin to highlight its entire electrical/pneumatic net with a live tooltip[cite: 3].
- **Built-in Netlist Self-Test:** Automatically validates all wire and air-tube connections on startup and logs the result in the Virtual Terminal[cite: 3].

### 2. 100 Hz Pneumatic & Respiratory Physics Engine
- **Blower Lag Model:** First-order centrifugal turbine dynamics (`τ = 50 ms`, `P_max = 28 cmH₂O`) driven by ESP32 PWM (`GPIO 25`)[cite: 3, 5].
- **Venturi Flow Sensor (`MPXV7002DP`):** Computes differential pressure (`ΔP = k · Q · |Q|`) across the throat taps with realistic ADC quantization and Gaussian noise[cite: 3].
- **Mask Gauge Pressure (`MPXV5004DP`):** Tracks static airway pressure with sensor drift and noise, scaled down through `10 kΩ / 15 kΩ` voltage dividers to protect the ESP32's 3.3V ADC1 pins[cite: 3].
- **Intentional Leak & Patient Lungs:** Nonlinear orifice leak (`Q_leak = C_leak · √P_mask`) plus animated lungs that expand/contract with airflow and shift color during hypoxia (`SpO₂ < 92%`)[cite: 3].
- **SpO₂-Driven Auto-CPAP:** In `AUTO-CPAP` mode, the controller automatically titrates target pressure upward during hypoxia/apnea and ramps back down once oxygen saturation stabilizes[cite: 3].

### 3. Interactive Controls & Clinical Scenarios
- **Rotary Knobs on Schematic:** Drag vertically or scroll directly on the **`P_SET`** (`4–20 cmH₂O`) and **`SpO₂`** (`75–100%`) potentiometers[cite: 3].
- **On-Board Switches:** Click **`SW1`** to toggle `AUTO-CPAP / MANUAL` mode, **`SW2`** to silence/mute alarms, or click **`BUZ1`** to test the active buzzer[cite: 3].
- **Top Toolbar Scenarios:** Instantly inject `Normal`, `Low SpO₂`, `Hypopnea`, `Apnea`, `Mask Slip`, `Disconnect`, or `Over-P` faults—or run the automated **`Auto-Demo`** sequence[cite: 3].
- **Synthesized Web Audio:** Real-time blower hum, breathing airflow noise, mask-leak hiss, button clicks, and clinical alarm beeps (with mute & volume slider)[cite: 3].

### 4. Built-in Virtual Instruments
- **OLED Inspector (`SSD1306 128×64`, I²C `0x3C`):** True pixel-accurate monochrome display cycling between pressure/oximetry and flow/leak pages, switching to flashing alarm screens during faults[cite: 3].
- **Virtual Terminal (Serial Monitor — 115200 baud):** Collapsible log streaming timestamped telemetry packets (`Pset`, `Pmask`, `Flow`, `Leak`, `RR`, `VT`, `SpO₂`, `HR`, `PWM`, `Mode`, `Event`) with autoscroll and color-coded alerts[cite: 3].
- **Waveform Plotter (Floating Window):** Live multi-channel oscilloscope plotting `P_set`, `P_mask`, `Q_patient`, `SpO₂ %`, and `Q_leak`[cite: 3].
- **MicroSD CSV Logger (Floating Window):** Records timestamped rows in real time with one-click **`.CSV` export**[cite: 3].

---

## Hardware Architecture & Pinout (Simulation Netlist)

| Subsystem | Component | ESP32 DevKitC Pin | Notes |
| --- | --- | --- | --- |
| **Mask Pressure** | `MPXV5004DP` (`U5`) | `VP` (`GPIO 36`) | via `R1 (10 kΩ) / R2 (15 kΩ)` divider |
| **Venturi Airflow** | `MPXV7002DP` (`U4`) | `VN` (`GPIO 39`) | via `R3 (10 kΩ) / R4 (15 kΩ)` divider |
| **Target Pressure Knob** | `RV1` 10k Pot | `GPIO 34` | `4–20 cmH₂O` setpoint input |
| **SpO₂ Simulator Knob** | `RV2` 10k Pot | `GPIO 35` | `75–100%` manual SpO₂ override |
| **Auto / Manual Switch** | `SW1` | `GPIO 32` | Toggles Auto-CPAP titration |
| **Alarm Mute Button** | `SW2` | `GPIO 33` | Silences active buzzer alerts |
| **BLDC Blower PWM** | `DRV1` → `BLW` | `GPIO 25` | via `R5 (220 Ω)` series / `R6 (10 kΩ)` pull-down |
| **Alarm Buzzer Driver** | `BC547` (`Q2`) → `BUZ1` | `GPIO 26` | via `R7 (1 kΩ)` base resistor |
| **Red Alarm LED** | `D2` | `GPIO 27` | via `R8 (220 Ω)` current limiter |
| **Green OK LED** | `D1` | `GPIO 14` | via `R9 (220 Ω)` current limiter |
| **I²C Bus (OLED + SpO₂)** | `SSD1306` + `MAX30102` | `GPIO 21` (SDA), `GPIO 22` (SCL) | `R10 / R11 (4.7 kΩ)` pull-ups to `+3.3V EXT` |
| **SpO₂ Interrupt** | `MAX30102` (`U6`) | `GPIO 4` | Active interrupt line |
| **MicroSD Logger (VSPI)** | `SD1` | `CS:5, SCK:18, MOSI:23, MISO:19` | Offline CSV session logging |

*Note: External `+3.3V` power comes from the dedicated `AMS1117` regulator (`U3`) and is intentionally isolated from the ESP32's onboard `3V3` pin[cite: 3].*

---

## How to Run Locally
No build tools, dependencies, or server required:
1. Clone or download this repository.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Click anywhere on the canvas to enable Web Audio, then experiment with the toolbar scenarios, rotary knobs, and virtual instruments.

---

## Academic Context & Team
**MIT Academy of Engineering, Department of E&TC Engineering**  
TY-BTech Major Project — *Development of a Low-Cost Smart CPAP Prototype for Sleep Apnea Monitoring and Pressure Regulation*[cite: 6]

- **Guide:** Dr. Kalpana Pawase[cite: 6]
- **Team Members:** Harshal Patil, Tanish Rayalkar, Arjun Patil, Ishwar Giram[cite: 6]

---

## References
1. Patil, S. P., et al. (2019). *Treatment of Adult Obstructive Sleep Apnea with Positive Airway Pressure: An American Academy of Sleep Medicine Clinical Practice Guideline.* Journal of Clinical Sleep Medicine, 15(2), 335–343[cite: 6].
2. Patil, S. P., et al. (2019). *Treatment of Adult Obstructive Sleep Apnea with Positive Airway Pressure: An American Academy of Sleep Medicine Systematic Review, Meta-Analysis, and GRADE Assessment.* Journal of Clinical Sleep Medicine, 15(2), 301–334[cite: 6].
3. Uddin, M. B., Chow, C. M., & Su, S. W. (2018). *Classification methods to detect sleep apnea in adults based on respiratory and oximetry signals: a systematic review.* Physiological Measurement, 39(3), 03TR01[cite: 6].
4. Tyagi, P. K., & Agarwal, D. (2023). *A comprehensive review on automated sleep apnea detection using physiological signals.* Biomedical Engineering Letters, 13, 293–312[cite: 6].
