# Overview

This project implements an embedded Linux–based edge system using a Raspberry Pi and the SunFounder PiCar-4WD kit to demonstrate sensor-driven control and middleware-based communication. The system focuses on obstacle detection and avoidance using an ultrasonic sensor, combined with motor control for navigation.

The Raspberry Pi runs a custom Yocto-based Linux image and hosts the application responsible for sensor acquisition, decision-making, and actuation. MQTT is used to enable remote monitoring and control, simulating a lightweight service-oriented communication model similar to modern automotive and IoT edge systems.

# Goals:

* Build a production-like embedded Linux system using Yocto for Raspberry Pi
* Interface PiCar hardware (ultrasonic sensor, line tracking sensors, motor driver) from a custom Linux image
* Implement obstacle avoidance using ultrasonic sensing
* Enable MQTT-based telemetry and remote control
* Demonstrate an edge device architecture with sensing, processing, and actuation

# Motivation:

* Bridge theoretical embedded Linux concepts with real hardware implementation
* Gain hands-on experience with Yocto in a robotics/edge system
* Understand middleware communication (MQTT) in distributed systems
* Create a reusable reference for Raspberry Pi–based embedded platforms

# Block Diagram (Logical Architecture):

```
+---------------------------+        MQTT        +--------------------------+
|     Remote Client         | <-----------------> |     MQTT Broker          |
| (Laptop / CLI Tool / UI)  |                    | (Mosquitto - Pi/Remote)  |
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
                +----------------+        +------------------+          +------------------+
                | Ultrasonic     |        | Line Tracking    |          | Motor Driver     |
                | Sensor         |        | Sensors          |          | (PWM Control)    |
                +----------------+        +------------------+          +------------------+
                         |                         |                             |
                         +--------------------+----+-----------------------------+
                                              |
                                      +------------------+
                                      | Control Logic    |
                                      | (C++/Python App) |
                                      +------------------+
                                              |
                                      +------------------+
                                      | PiCar-4WD Chassis|
                                      +------------------+
```

Reference: [https://docs.sunfounder.com/projects/picar-4wd/en/latest/](https://docs.sunfounder.com/projects/picar-4wd/en/latest/)

---

# Target Build System:

Yocto Project will be used as the build system.

---

# Hardware Platform:

* Raspberry Pi 4 Model B as the main compute platform
* SunFounder PiCar-4WD kit including:

  * Ultrasonic sensor (primary for obstacle avoidance)
  * Line tracking sensors
  * Motor driver and chassis

# Build platform support:

* meta-raspberrypi Yocto BSP layer will be used

* GPIO, PWM, and I2C interfaces will be enabled via Yocto configuration

* Hardware documentation: [https://docs.sunfounder.com/projects/picar-4wd/en/latest/](https://docs.sunfounder.com/projects/picar-4wd/en/latest/)

* Hardware will be self-sourced (1x Raspberry Pi 4 + 1x PiCar-4WD kit)

---

# Open Source Projects Used:

* Yocto Project (build system)
* meta-raspberrypi (BSP layer)
* Mosquitto MQTT broker
* Eclipse Paho MQTT client
* SunFounder PiCar-4WD Python libraries (partially referenced/adapted)

---

# Previously Discussed Content

* Linux system programming concepts (processes, file I/O)
* Socket programming concepts (mapped to MQTT communication)
* Cross-compilation basics
* Embedded Linux filesystem and boot flow
* IPC fundamentals

---

# New Content:

Discussed but not implemented previously:

* Yocto image customization and layer creation
* BSP integration for Raspberry Pi
* Systemd service integration in embedded systems
* Hardware interfacing via GPIO/PWM/I2C in custom Linux builds

Completely new content:

* MQTT publish/subscribe communication model
* Obstacle avoidance logic using ultrasonic sensing
* Real-time control loop integration (sensor → decision → actuator)
* Edge device architecture with remote telemetry and control

---

# Shared Material:

* Reference to SunFounder PiCar example implementations (adapted, not reused directly)
* No direct reuse from previous student coursework
 
---

# Group Overview:

Individual project

---

# Source Code Organization

Application repository will be hosted at:
https://github.com/cu-ecen-aeld/final-project-vinod1257.git

Additional repositories:

* mqtt-interface-lib (shared communication layer)
* hardware-abstraction-layer (GPIO, PWM wrappers)

---

# Group Overview

Individual project (this section can be removed if not required)

---

# Schedule Page

https://github.com/users/vinod1257/projects/2/views/1