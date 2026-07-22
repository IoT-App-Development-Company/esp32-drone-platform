# ESP-Drone

> **An open-source ESP32-based drone platform for learning, research, and rapid UAV development.**

ESP-Drone is an open-source quadcopter platform developed by **Espressif Systems**, built around the **ESP32**, **ESP32-S2**, and **ESP32-S3** Wi-Fi microcontrollers. The drone can be controlled wirelessly using a mobile application or compatible gamepad over Wi-Fi.

Designed with simplicity, modularity, and extensibility in mind, ESP-Drone provides an excellent foundation for embedded systems education, robotics research, and custom drone development.

The flight control firmware is based on the well-known **Crazyflie** project and is distributed under the **GPL v3.0** license.

---

## Supported Platforms

ESP-Drone currently supports:

- ESP32
- ESP32-S2
- ESP32-S3

**Recommended Development Environment**

- ESP-IDF **Release v4.4**

---

## Features

- Wi-Fi based drone control
- Mobile application support
- Gamepad control
- Stable flight control
- Modular firmware architecture
- Open-source hardware and software
- Extensible sensor support
- Compatible with Crazyflie ecosystem

---

## Flight Modes

The firmware currently supports:

- Stabilize Mode
- Height Hold Mode*
- Position Hold Mode*
- Manual App Control
- Crazyflie Client (CFClient) Support

> **Note:** Height Hold and Position Hold require additional expansion hardware such as altitude and positioning sensors.

---

## Documentation

Useful resources for getting started with ESP-Drone:

- **Getting Started Guide**
- **Hardware Schematics**
- **ESP-Drone iOS Application**
- **ESP-Drone Android Application**
- **ESP-IDF Documentation**

---

## Project Architecture

```text
          Mobile App / Gamepad
                    │
                Wi-Fi Control
                    │
        +-------------------------+
        |         ESP32           |
        |   Flight Controller     |
        +------------+------------+
                     │
        Sensor Fusion & PID Control
                     │
         +-----------+-----------+
         |                       |
       IMU                   ESC Outputs
         |                       |
         +-----------+-----------+
                     │
                 Brushless Motors
```

---

## Applications

ESP-Drone is suitable for:

- DIY drone projects
- STEM & STEAM education
- Robotics research
- Embedded systems development
- Flight controller experimentation
- UAV prototyping
- Academic projects

---

## Third-Party Components

ESP-Drone incorporates several open-source components.

| Component | License | Source |
|-----------|---------|--------|
| Crazyflie Firmware | GPL v3.0 | Bitcraze |
| ESP-DSP Library | Open Source | WhyEngineer |

The primary flight control implementation is derived from the Crazyflie firmware developed by Bitcraze.

---

## Support

ESP-Drone is currently in maintenance mode with limited official support.

Community contributions, issue reports, and pull requests are always welcome.

---

## Acknowledgements

Special thanks to the following projects and communities:

- **Bitcraze** for the Crazyflie open-source flight controller
- **Espressif Systems** for the ESP32 platform and ESP-IDF framework
- **WhyEngineer** for the ESP-DSP library

Their contributions have made ESP-Drone possible and continue to support embedded drone development worldwide.