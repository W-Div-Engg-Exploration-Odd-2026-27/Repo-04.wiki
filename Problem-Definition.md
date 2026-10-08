# Desk Assistant Robot 🤖

A compact and quiet desk assistant robot designed to deliver small tools, stationery, components, and other desk items quickly across a standard desk surface.

The robot uses motor-driven wheels for movement, ultrasonic sensors for obstacle detection, and IR cliff sensors to detect desk edges and prevent falls.

---

## Project Objective

The main objective of this project is to design and develop a compact, quiet, and modular desk assistant robot that can:

- Deliver requested tools and desk items within **10 seconds**.
- Carry a payload of up to **500 grams**.
- Navigate across a standard desk surface using motor-driven wheels.
- Detect and avoid obstacles using ultrasonic sensors.
- Detect desk edges using IR cliff sensors.
- Operate continuously for a minimum of **2 hours** on a single battery charge.
- Maintain an operational noise level of **45 dB or less at 1 meter**.
- Allow quick replacement of worn wheels or the battery.
- Remain within the specified size, weight, and cost constraints.

---

# Questions and Answers

| No. | Questions | Answers | Objective | Function | Constraint |
|---:|---|---|:---:|:---:|:---:|
| 1 | what is the main task of the robot? | Assist the user with quick tool delivery and desk management | ✅ | — | — |
| 2 | What can the robot deliver? | Small tools,stationary,components,and other desk items | — | ✅ | — |
| 3 | How does the user request an item? | The user can give a command using buttons or simple interface | — | ✅ | — |
| 4 | How does the robot move? | It moves using motor driven wheels | — | ✅ | — |
| 5 | What is the maximum payload the robot can carry? | Up to 500 grams | — | — | ✅ |
| 6 | What are the maximum physical dimensions of the robot? | Footprint cannot exceed 20cmx20cmx15cm | — | — | ✅ |
| 7 | How does the robot detect obstacles? | Ultrasonic sensors detect obstacles | ✅ | — | — |
| 8 | How does the robot detect avoid falling off edges? | IR cliff sensors detect desk boundaries | ✅ | — | — |
| 9 | How long must the robot operate on a single battery charge? | Minimum 2 hours of continuous operation | — | — | ✅ |
| 10 | What is the goal regrading user reach time? | Deliver requested tools within 10 seconds across a standard desk surface | ✅ | — | — |
| 11 | What is the maximum allowable operational noise level? | Noise must not exceed 45dB measured at 1-meter distance | — | — | ✅ |
| 12 | How is the system powered? | Powered by a 2S/3S Li-ion battery pack | — | ✅ | — |
| 13 | How is the system recharged? | Rechargeble via a 5V/2A USB-C port | — | ✅ | — |
| 14 | What is the maximum acceptable total weight of the robot? | Total empty weight must not exceed 1.5kg | — | — | ✅ |
| 15 | What is the total devepolment and production cost limit? | Bill of materials cost must remain under Rs.3500 | — | — | ✅ |
| 16 | What is goal regarding ease of maintenance and assembly? | Designed modularly so worn wheels or battery can be replaced in 5 minutes | ✅ | — | — |

---

# Problem Definition

## Problem Definition Version 1.1

> Design a compact, quiet desk assistant robot that delivers small tools and stationery within 10 seconds to improve workspace efficiency. Using ultrasonic and IR sensors to avoid obstacles and desk edges.
>
> Feature a modular structure enabling wheel or battery replacement in under 5 minutes.

---

## Problem Definition Version 1.2

> Design a compact, quiet desk assistant robot that delivers small tools and stationery within 10 seconds to improve workspace efficiency. Using ultrasonic and IR sensors to avoid obstacles and desk edges.
>
> Feature a modular structure enabling wheel or battery replacement in under 5 minutes.
>
> The robot must be developed within a Bill of Materials budget of Rs.3500 while strictly maintaining an empty weight below 1.5kg and maximum physical dimensions within 20cm x 20cm x 15cm.
>
> Additionally, its operation limits require a noise level not exceeding 45 dB at 1 meter, a minimum continuous runtime of 2 hours on a single charge, and an edge-detection safety boundary to avoid falls.

---

## Problem Definition Version 1.3

> Design a compact, quiet desk assistant robot that delivers small tools and stationery within 10 seconds to improve workspace efficiency. Using ultrasonic and IR sensors to avoid obstacles and desk edges.
>
> Feature a modular structure enabling wheel or battery replacement in under 5 minutes.
>
> The robot must be developed within a Bill of Materials budget of Rs.3500 while strictly maintaining an empty weight below 1.5kg and maximum physical dimensions within 20cm x 20cm x 15cm.
>
> Additionally, its operation limits require a noise level not exceeding 45 dB at 1 meter, a minimum continuous runtime of 2 hours on a single charge, and an edge-detection safety boundary to avoid falls.
>
> The system accepts user commands via buttons or a simple interface to deliver small tools, stationery, and desk components across the desk using motor-driven wheels.
>
> Operationally, the robotic platform must be powered by an onboard 2S/3S Li-ion battery pack and support recharging via a standard 5V/2A USB-C port.

---

# Key Specifications

| Specification | Requirement |
|---|---|
| **Robot Type** | Desk Assistant Robot |
| **Main Function** | Tool and desk-item delivery |
| **Maximum Payload** | 500 g |
| **Maximum Dimensions** | 20 cm × 20 cm × 15 cm |
| **Maximum Empty Weight** | 1.5 kg |
| **Target Delivery Time** | ≤ 10 seconds |
| **Obstacle Detection** | Ultrasonic sensors |
| **Edge Detection** | IR cliff sensors |
| **Minimum Runtime** | 2 hours |
| **Maximum Noise** | 45 dB at 1 meter |
| **Battery** | 2S/3S Li-ion battery pack |
| **Charging** | 5V/2A USB-C |
| **Maximum BOM Cost** | ₹3500 |
| **Maintenance** | Wheel/battery replacement within 5 minutes |
| **Movement** | Motor-driven wheels |
| **User Input** | Buttons or simple interface |

---

# System Overview

The robot can be divided into the following major modules:
```

┌───────────────────────┐ │ USER INPUT │ │ Buttons / Interface │ └───────────┬───────────┘ │ ▼ ┌───────────────────────┐ │ MICROCONTROLLER │ │ Control Unit │ └───────┬───────┬───────┘ │ │ ┌─────────────┘ └─────────────┐ ▼ ▼ ┌──────────────────┐ ┌──────────────────┐ │ Ultrasonic │ │ IR Cliff Sensors │ │ Obstacle Sensors │ │ Edge Detection │ └────────┬─────────┘ └────────┬─────────┘ │ │ └────────────────┬───────────────────┘ ▼ ┌───────────────────────┐ │ MOTOR CONTROLLER │ └───────────┬───────────┘ │ ┌──────┴──────┐ ▼ ▼ ┌─────────┐ ┌─────────┐ │ Motor │ │ Motor │ │ Left │ │ Right │ └────┬────┘ └────┬────┘ │ │ ▼ ▼ ┌─────────────────┐ │ WHEELS │ └─────────────────┘

┌───────────────────────────────┐ │ 2S/3S Li-ion Battery │ │ 5V/2A USB-C Charging │ └───────────────────────────────┘

```

---

# Main Features

## 🚚 Quick Delivery

The robot is designed to deliver requested tools and desk components within **10 seconds** across a standard desk surface.

## 📦 Payload Capacity

The robot can carry a maximum payload of **500 grams**, suitable for:

- Small tools
- Stationery
- Electronic components
- Small desk accessories
- Other lightweight desk items

## 🛞 Motor-Driven Movement

The robot uses motor-driven wheels to move around the desk surface.

## 📡 Obstacle Detection

Ultrasonic sensors are used to detect obstacles in the robot's path and assist with collision avoidance.

## 🛡️ Edge Detection

IR cliff sensors detect desk boundaries and help prevent the robot from driving off the edge.

## 🔋 Long Runtime

The system is designed for a minimum continuous operating time of **2 hours** on a single battery charge.

## 🔌 USB-C Charging

The battery system supports charging through a **5V/2A USB-C port**.

## 🔧 Modular Design

The robot is designed with a modular structure so that worn wheels or the battery can be replaced within **5 minutes**.

## 🔇 Low Noise

The robot must operate at a maximum noise level of **45 dB measured at 1 meter**.

---

# Design Constraints

The robot must satisfy the following constraints:
```

Maximum Payload : 500 g Maximum Dimensions : 20 cm × 20 cm × 15 cm Maximum Empty Weight : 1.5 kg Minimum Runtime : 2 hours Maximum Noise : 45 dB @ 1 m Maximum BOM Cost : ₹3500 Target Delivery Time : ≤ 10 seconds Maintenance Time : ≤ 5 minutes Charging : 5V / 2A USB-C Battery : 2S / 3S Li-ion

```

---

# Proposed Hardware

The final hardware selection can be adjusted according to availability and the ₹3500 BOM constraint.

Possible hardware modules include:

- Microcontroller
- Ultrasonic sensors
- IR cliff sensors
- DC geared motors
- Motor driver
- Wheels
- 2S/3S Li-ion battery pack
- USB-C charging circuit
- Power management circuit
- Push buttons or user interface
- Robot chassis
- Delivery tray/container
- Wiring and connectors

---

# Software

The software will be responsible for:

1. Receiving the user's item request.
2. Determining the required movement.
3. Controlling the motors.
4. Monitoring ultrasonic obstacle sensors.
5. Monitoring IR cliff sensors.
6. Stopping the robot when an obstacle is detected.
7. Preventing movement toward detected desk edges.
8. Navigating toward the requested location.
9. Delivering the requested item.
10. Returning or waiting for the next command.

---

# Safety Logic

The robot should continuously monitor its surroundings.
```

START │ ▼ Receive User Command │ ▼ Check Cliff Sensors │ ├── Edge Detected ──► STOP │ ▼ Check Ultrasonic Sensors │ ├── Obstacle Detected ──► STOP / AVOID │ ▼ Move Toward Destination │ ▼ Reach Delivery Location │ ▼ Deliver Item │ ▼ Wait for Next Command

```

---

# Project Goals

The completed robot should demonstrate:

- Compact mechanical design
- Autonomous desk navigation
- Obstacle avoidance
- Edge/fall prevention
- Fast item delivery
- Low-noise operation
- Modular maintenance
- USB-C charging
- Efficient battery usage
- Low-cost construction

---

# Repository Structure

A possible GitHub repository structure is:
```

desk-assistant-robot/ │ ├── README.md │ ├── firmware/ │ ├── main.ino │ ├── motor_control.ino │ ├── ultrasonic.ino │ └── cliff_sensor.ino │ ├── hardware/ │ ├── circuit/ │ ├── pcb/ │ └── schematics/ │ ├── mechanical/ │ ├── chassis/ │ ├── wheel_mount/ │ └── delivery_tray/ │ ├── documentation/ │ ├── requirements.md │ ├── testing.md │ └── design_notes.md │ ├── images/ │ ├── prototype.jpg │ ├── circuit.jpg │ └── final_robot.jpg │ └── LICENSE

```

---

# Future Improvements

Possible future improvements include:

- Wireless control through a mobile application
- Voice-based item requests
- Automatic item identification
- Improved path planning
- Battery-level monitoring
- Wireless charging
- More accurate desk localization
- Multiple delivery locations
- Smartphone/web-based control interface

---

# Project Status

🚧 **Status: Design and Development**

The current project is focused on defining the requirements, constraints, system architecture, mechanical design, electronics, and control software for the desk assistant robot.

---

# License

This project is intended for educational and prototype development purposes.
```

**One small note:** I have preserved your original Questions/Answers wording, including things like `stationary`, `Rechargeble`, `regrading`, and `devepolment`, because you asked to keep that section as it is. The rest of the README uses cleaner technical wording.