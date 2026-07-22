# ESP32 Drone PCB Project

> **An open-source ESP32-based drone flight controller designed for DIY quadcopters, robotics, and UAV research.**

This repository contains a custom-designed **ESP32 Drone PCB** developed for lightweight quadcopters. The board integrates the essential interfaces required for flight control, including motor outputs, IMU connectivity, power management, programming, and expansion peripherals.

Designed around the **ESP32-WROOM** module, the hardware is compatible with the **ESP-Drone** open-source firmware and Android application, providing a complete platform for learning, experimentation, and custom drone development.

---

# Features

- ESP32-WROOM based flight controller
- Compact PCB optimized for quadcopters
- Integrated power distribution
- ESC interfaces for brushless motors
- IMU sensor support (MPU6050)
- Optional GPS connectivity
- USB-UART programming interface
- Status LEDs
- Expansion headers for additional peripherals
- Compatible with ESP-Drone firmware
- Android application support
- Open-source hardware design

---

# Hardware Overview

The PCB has been designed to provide a simple yet expandable drone platform suitable for educational projects, research, and DIY UAV development.

### Main Components

- ESP32-WROOM Module
- MPU6050 IMU
- XT60 Battery Connector
- ESC Outputs
- Power Supply Circuit
- Status LEDs
- Programming Header
- Sensor Expansion Connectors

The modular layout allows additional peripherals such as GPS modules, telemetry radios, or external sensors to be integrated with minimal modifications.

---

# Specifications

| Feature | Description |
|----------|-------------|
| Microcontroller | ESP32-WROOM |
| Flight Sensor | MPU6050 (Accelerometer + Gyroscope) |
| Motor Outputs | 4 ESC Connections |
| Battery Input | XT60 LiPo Connector |
| Programming | USB to UART |
| Communication | Wi-Fi & Bluetooth |
| Firmware | ESP-Drone |
| Mobile Control | ESP-Drone Android App |

---

# Bill of Materials (BOM)

| Component | Quantity | Description |
|-----------|---------:|-------------|
| ESP32-WROOM Module | 1 | Main microcontroller |
| MPU6050 IMU | 1 | Accelerometer & Gyroscope |
| XT60 Connector | 1 | LiPo battery input |
| USB-UART Header | 1 | Programming & debugging |
| 4-in-1 ESC or Individual ESCs | 1 Set | Brushless motor control |
| LEDs | 2 | Power & status indication |
| Capacitors | Multiple | Power filtering & decoupling |
| Resistors | Multiple | Pull-ups and signal conditioning |
| Pin Headers | As required | Peripheral connections |
| Drone Frame | 1 | Quadcopter chassis |
| Brushless Motors | 4 | Flight propulsion |
| Propellers | 4 | Flight system |

---

# PCB Design

The PCB has been designed with an emphasis on:

- Compact footprint
- Clean signal routing
- Stable power distribution
- Easy assembly
- Expandable hardware interfaces
- Reliable programming access

The design is suitable for both prototype development and small-scale manufacturing.

---

# Firmware

The hardware is designed to work with the **ESP-Drone** open-source firmware.

The repository includes:

- Precompiled firmware binaries
- Source code
- Flashing instructions
- Configuration files

Firmware can be flashed directly using a USB-to-UART adapter or rebuilt from source using the ESP-IDF development environment.

---

# Android Application

The drone can be controlled using the **ESP-Drone Android App**, which provides:

- Manual flight control
- Wireless communication
- Flight parameter configuration
- Sensor calibration
- Real-time telemetry

The application package (`ESP-Drone.apk`) is included in this repository for convenience.

---

# Repository Structure

```text
ESP32-Drone/
│
├── Hardware/
│   ├── Schematics
│   ├── PCB Layout
│   ├── Gerber Files
│   └── BOM
│
├── Firmware/
│   ├── Source Code
│   ├── Binaries
│   └── Documentation
│
├── Images/
│   ├── Schematic
│   ├── PCB
│   └── 3D View
│
└── Documentation/
```

---

# PCB Preview

## Schematic

![Schematic](./Schematic_ESP32-Drone.jpg)

---

## PCB Layout

![PCB Layout](./PCB_Top.png)

---

## 3D View

![3D View](./3D_View.jpg)

---

# Applications

This project can be used for:

- DIY quadcopters
- Embedded systems learning
- Robotics projects
- Flight controller development
- PCB design practice
- UAV research
- Educational demonstrations
- Prototype drone platforms

---

# Future Improvements

Planned enhancements include:

- STM32 flight controller version
- Integrated barometer
- Magnetometer support
- GPS module integration
- Battery voltage monitoring
- Current sensing
- Onboard data logging
- LoRa telemetry
- CAN bus expansion
- USB-C programming
- Improved EMI protection
- Manufacturing optimization


# License

This project is based on the open-source **ESP-Drone** platform and follows the original project license.

Refer to:

```
Firmware/esp-drone/LICENSE
```

for complete licensing information.

---

# Acknowledgements

Special thanks to the **Espressif Systems** team and the open-source drone community for developing the ESP-Drone platform and providing the foundation for this project.

Contributions, improvements, and pull requests are always welcome.
