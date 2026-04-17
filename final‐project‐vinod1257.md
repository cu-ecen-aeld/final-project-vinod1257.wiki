# Overview

This project demonstrates an embedded Linux–based edge system using a Raspberry Pi–powered robotic car (PiCar-4WD) as a practical platform to explore automotive-style software architecture concepts such as sensor-actuator interaction, middleware communication, and custom Linux image creation.

The primary goal is to build a reproducible, production-like embedded stack using Yocto, deploy it on Raspberry Pi, and implement a simple distributed communication use case using MQTT. The system will simulate a lightweight “edge ECU” capable of collecting sensor data (ultrasonic, camera, line tracking), processing it locally, and communicating with external systems (e.g., monitoring dashboard or remote controller).

# Motivation:

* Bridge gap between academic Linux concepts and real embedded automotive/IoT systems
* Hands-on exposure to Yocto-based production image builds
* Demonstrate middleware communication (MQTT) similar to service-oriented architectures
* Create a reusable reference project for Raspberry Pi–based edge platforms

# Block Diagram (Logical Architecture)

```
+---------------------------+        MQTT        +--------------------------+
|     Remote Client         | <-----------------> |     MQTT Broker          |
|  (Laptop / Cloud / UI)    |                    | (Mosquitto on Pi/Remote) |
+---------------------------+                    +--------------------------+
                                                     |
                                                     |
                                             +-------------------+
                                             |   Raspberry Pi    |
                                             |  (Yocto Linux OS) |
                                             +-------------------+
                                              |    |        |
                         +--------------------+    |        +--------------------+
                         |                         |                             |
                +----------------+        +----------------+           +------------------+
                | Ultrasonic     |        | Camera Module  |           | Line Tracking    |
                | Sensor         |        | (CSI Interface)|           | Sensors          |
                +----------------+        +----------------+           +------------------+
                         |                         |                             |
                         +--------------------+----+-----------------------------+
                                              |
                                      +------------------+
                                      | Control Logic    |
                                      | (C++/Python App) |
                                      +------------------+
                                              |
                                      +------------------+
                                      | Motor Driver     |
                                      | (PWM Control)    |
                                      +------------------+
                                              |
                                      +------------------+
                                      | PiCar-4WD Chassis|
                                      +------------------+
```

# Key interactions:

* Sensors → Application → MQTT publish
* MQTT subscribe → Application → Actuator control
* Remote client interacts via MQTT topics

---

# Target Build System

Yocto Project will be used as the build system.

Rationale:

* Industry-aligned (used in automotive, embedded Linux products)
* Fine-grained control over root filesystem, kernel, and packages
* Ability to create reproducible and minimal production-grade images
* Supports layering (meta-raspberrypi, custom meta layer for project)

---

# Hardware Platform

Primary Hardware:

* Raspberry Pi 4 Model B (primary compute platform)
* PiCar-4WD kit (SunFounder) including:

  * Ultrasonic sensor
  * Camera module
  * Line tracking sensors
  * Motor driver and wheels

# Supporting details:

* Yocto BSP layer: meta-raspberrypi
* Documentation: [https://docs.sunfounder.com/projects/picar-4wd/en/latest/](https://docs.sunfounder.com/projects/picar-4wd/en/latest/)
* Interfaces used:

  * GPIO (motor + sensors)
  * I2C (sensor modules if applicable)
  * CSI (camera)
  * PWM (motor control)

# Hardware sourcing:

* Raspberry Pi and PiCar kit will be self-sourced
* No dependency on department hardware

---

# Open Source Projects Used

* Yocto Project (core build system)
* meta-raspberrypi (BSP layer)
* Mosquitto MQTT broker
* Eclipse Paho MQTT client (C/C++ or Python)
* OpenCV (optional, for camera processing use case)
* SunFounder PiCar-4WD Python libraries (adapted or partially reused)

---

# Previously Discussed Content

The project builds upon the following previously covered concepts:

* Linux process model and system programming
* Socket programming (mapped conceptually to MQTT communication)
* Cross-compilation basics
* Embedded Linux filesystem structure
* Kernel and driver interaction basics

---

# New Content

Content discussed but not implemented previously:

* Yocto layer creation and customization
* BSP integration for Raspberry Pi
* Systemd service integration in embedded Linux
* Hardware interfacing via GPIO/I2C/PWM in production image

Completely new content:

* MQTT-based publish/subscribe communication model
* Edge device to cloud communication pattern
* Integration of robotics platform (PiCar) with embedded Linux
* Sensor fusion and real-time control loop design
* Performance considerations for embedded edge systems

---

# Shared Material

* SunFounder PiCar example code will be referenced and adapted (not directly reused as-is)
* Any reused components will be modified to fit Yocto-based deployment instead of standard Raspberry Pi OS
* No direct reuse from previous student submissions

---

# Source Code Organization

Yocto Repository will be hosted at:
[TBD – e.g., [https://github.com/](https://github.com/)<user>/yocto-picar-platform]

Application repository will be hosted at:
[TBD – e.g., [https://github.com/](https://github.com/)<user>/picar-edge-app]

Additional repositories:

* mqtt-interface-lib (shared communication layer)
* hardware-abstraction-layer (GPIO, PWM wrappers)

---

# Group Overview

Individual project (this section can be removed if not required)

---

# Schedule Page

[TBD – Link to project schedule / milestones page]
