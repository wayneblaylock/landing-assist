# Flight Director for Landing of a Fixed-Wing Aircraft

**An Advisory Landing-Assist System for the Last 50 ft AGL**

**Authors:** Derrick Peabody, Christian Morell, Wayne Blaylock  
**Advisor:** Dr. Afsaneh Minaie  
**Course:** ECE 4900 – Electrical and Computer Engineering Capstone I  
**Institution:** Utah Valley University  
**Semester:** Fall 2026

[Full First-Semester Report (PDF)](docs/Capstone_First_Semester_Report.pdf)

---

## Abstract

This project presents the design of a portable, advisory flight director for the final 50 ft AGL of landing in small fixed-wing general-aviation aircraft. Landing accounts for the largest share of noncommercial fixed-wing accidents; the flare in particular requires continuous coordination of height above the runway, descent rate, airspeed, and pitch attitude. Most light aircraft lack any dedicated cue for this maneuver.

The system measures slant range with a LightWare SF20/C single-beam LiDAR, attitude and rates with a Bosch BMI088 6-axis IMU processed by a Madgwick filter, and indicated airspeed with a TE Connectivity MS4525DO differential-pressure sensor. These sensors, together with power management and an ESP32-S3 microcontroller, reside on a custom 4-layer PCB inside a self-contained, battery-powered enclosure that clamps to an aircraft strut. Raw measurements are converted to AGL, attitude, and airspeed and supplied to two models: **Model A**, a deep neural network trained by reinforcement learning that outputs a suggested pitch, and **Model T**, a rule-based integrity monitor that withholds the cue whenever sensor data are inconsistent or outside expected envelopes.

The pilot sees an artificial horizon on a smartphone that joins the ESP32-S3’s local Wi-Fi access point. The display shows actual pitch, the Model-A suggested pitch, and a height tape. The system is strictly advisory; the pilot remains in full control and may ignore the cues at any time.

By the end of the first semester, sensor selection and characterization are complete, firmware drivers for all three sensors have been written and bench-verified, the custom PCB has been laid out in KiCAD, and the web-based attitude director has been prototyped. Remaining work for the second semester comprises PCB fabrication and assembly, enclosure completion, model training and integration, full-system testing, and preparation for preliminary flight evaluation on a drone. The results to date indicate that a low-cost, non-invasive landing-assist instrument suitable for training and recreational flying is technically feasible.

---

## Contents

- [Motivation](#motivation)
- [Goals](#goals)
- [System Overview](#system-overview)
- [Theory and Design Methods](#theory-and-design-methods)
- [Hardware](#hardware)
- [Software](#software)
- [Web UI](#web-ui)
- [Mechanical](#mechanical)
- [Repository Structure](#repository-structure)
- [Status and Next Steps](#status-and-next-steps)
- [Acknowledgements](#acknowledgements)

---

## Motivation

Landing is one of the more challenging skills for student pilots because it requires multiple actions to be performed simultaneously. The pilot must maintain the correct airspeed, monitor position relative to the runway, and adjust controls for a stable descent. As the aircraft approaches the ground, the pilot must determine when to begin the flare and how much to raise the nose.

If the pilot raises the nose too early, the aircraft may lose excessive airspeed while still above the runway. If the maneuver begins too late, the aircraft may contact the runway with excessive vertical speed. Flight instructors teach this through repeated practice; a device that monitors conditions and displays a recommended pitch could provide additional feedback during training without directly controlling the aircraft.

![Intended aircraft](docs/images/fig1_aircraft.jpg)
*Figure 1: Intended aircraft for testing (experimental aircraft similar to a Cessna; a group member is a part owner and CFI).*

---

## Goals

- Develop a portable landing-assistance system that provides real-time pitch recommendations during the last 50 feet AGL.
- Measure height above the runway (AGL), pitch and roll, angular rates, and indicated airspeed.
- Process measurements with a machine-learning model to generate a suggested pitch cue.
- Display current attitude and the suggested pitch on a smartphone via a local Wi-Fi access point.
- Provide guidance only when sensor measurements are reliable; hide the cue otherwise.
- Record sensor data, model inputs, and outputs for later analysis.

---

## System Overview

The system is self-contained and clamps to a strut. Sensors feed an ESP32-S3, which hosts a local Wi-Fi access point. The pilot’s phone connects and displays an artificial horizon with actual and suggested pitch plus a height tape.

![Sensors mount and phone display](docs/images/fig3_sensors_mount.png)
*Figure 3: Sensors mount to a strut and serve a website for the pilot’s phone.*

The approach is strictly advisory. The pilot remains in full control and may ignore the cues at any time.

---

## Theory and Design Methods

### Landing Flare Physics

The landing flare pitch cue is the system’s core feature. It suggests a pitch attitude for the pilot to follow through the flare. The four primary forces on a fixed-wing aircraft are lift, weight, drag, and thrust. For this scope, thrust and drag are neglected relative to lift and weight. Weight direction is estimated from the IMU; lift depends on dynamic pressure, angle of attack, and wing geometry.

![Four forces of flight](docs/images/fig4_four_forces.png)
*Figure 4: The four forces of flight for fixed-wing aircraft.*

Key variables considered include height above ground, descent rate, airspeed, and current pitch/attitude.

### Height Above Ground from Single-Beam LiDAR

A downward-facing LightWare SF20/C LiDAR measures slant range. Because the beam is not necessarily vertical, AGL is computed from slant range using the IMU-derived pitch and roll plus a fixed mount offset, assuming a planar runway:

\[
\text{AGL} = \text{slant range} \times \cos(\theta_{\text{pitch}}) \times \cos(\theta_{\text{roll}}) + \text{mount offset}
\]

![AGL correction](docs/images/fig6_agl_correction.png)
*Figure 6: AGL calculated from slant range and known orientation.*

### Attitude and Airspeed

- **Attitude:** Bosch BMI088 6-axis IMU (accelerometer + gyroscope) processed by a Madgwick filter for pitch and roll estimates.
- **Airspeed:** TE Connectivity MS4525DO differential-pressure sensor on a pitot-static system. Differential pressure is converted to indicated airspeed via the standard Bernoulli relation, with calibration for offset and scale.

---

## Hardware

All electronics and the battery live on a custom 4-layer PCB inside the strut-mounted enclosure.

- **LiDAR:** LightWare SF20/C (or LW20/C) time-of-flight, UART.
- **Airspeed:** TE Connectivity MS4525DO-DS5AI001DP (±1 PSI, I2C).
- **IMU:** Bosch BMI088 (SPI).
- **MCU:** ESP32-S3-WROOM-1U (with external antenna).
- **Power:** Self-contained Li-ion pack with USB-C charging, boost to 5 V and buck to 3.3 V.

![LiDAR](docs/images/fig9_lidar.png)
*Figure 9: LightWare SF20/C LiDAR.*

![Airspeed sensor](docs/images/fig10_airspeed.png)
*Figure 10: TE Connectivity MS4525DO differential-pressure sensor.*

![IMU](docs/images/fig11_imu.png)
*Figure 11: Bosch BMI088 IMU.*

![ESP32-S3](docs/images/fig12_esp32.png)
*Figure 12: Espressif ESP32-S3-WROOM module.*

PCB layout was completed in KiCAD (see `hardware/KiCad/`).

---

## Software

### Architecture

Raw sensor data are filtered and converted to engineering units (AGL, attitude, airspeed, descent rate). These feed:

- **Model A:** Deep neural network (MLP) trained by reinforcement learning. Inputs include height, descent rate, airspeed, and attitude; output is a suggested pitch cue.
- **Model T:** Rule-based integrity monitor. It gates the cue on/off when data are inconsistent, unavailable, or outside expected envelopes (Model T “don’t_trust” state hides the cue).

The main loop runs under FreeRTOS: a high-priority sensor task, a guidance task for inference and integrity checks, and a background logging task.

Firmware is an ESP-IDF project (see `firmware/`). Drivers for all three sensors have been written and bench-verified.

### Web UI

The ESP32-S3 hosts a soft AP. A smartphone connects and loads a web page that renders:

- Artificial horizon (actual roll + actual pitch)
- Suggested-nose pitch cue from Model A
- Height tape (logarithmic AGL)
- Battery percentage

![Web UI prototype](docs/images/fig24_web_ui.png)
*Figure 24: Prototype web-based attitude director.*

---

## Mechanical

The PCB, sensors, and Li-ion battery are housed in a 3D-printed enclosure that clamps to an aircraft strut. No drilling or permanent modification of the airframe is required. The unit is self-contained and communicates wirelessly to the pilot’s phone.

![Case isometric](docs/images/fig25_case_iso.png)
*Figure 25: 3D model of the case (isometric view).*

![Case top](docs/images/fig26_case_top.png)
*Figure 26: 3D model of the case (top view).*

---

## Repository Structure

- `firmware/` — ESP-IDF project (sensor drivers, soft AP, web server, main loop)
- `hardware/` — KiCAD schematics/PCB and bill of materials
- `display/` — Pilot horizon GUI prototype
- `case/` — Mechanical enclosure design files
- `docs/` — First-semester report (PDF) and supporting images

---

## Status and Next Steps

**Completed (Fall 2026):**
- Sensor selection and characterization
- Firmware drivers for LiDAR, airspeed, and IMU (bench-verified)
- Custom 4-layer PCB layout in KiCAD
- Web-based attitude director prototype
- High-level architecture and model concepts defined

**Remaining (Spring 2027):**
- PCB fabrication and assembly
- Enclosure completion and integration
- Model A training (reinforcement learning) and Model T implementation
- Full-system testing
- Preliminary flight evaluation (initially on a drone)

The system is advisory only and does not fly the airplane. Effectiveness will be established through simulation, bench testing, and controlled flight evaluation.

---

## Acknowledgements

We thank our capstone professor, Dr. Afsaneh Minaie, for her guidance, support, and feedback. We also thank the Department of Electrical and Computer Engineering at Utah Valley University and everyone who provided technical advice, aviation knowledge, and support throughout the semester.

---

*This README is adapted from the first-semester capstone report. The full document, including additional figures, measurement methods, constraints, and appendices, is available in [`docs/Capstone_First_Semester_Report.pdf`](docs/Capstone_First_Semester_Report.pdf).*
