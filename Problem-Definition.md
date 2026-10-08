# 🤖 Desk Assistance Robot

A compact and quiet robot designed to assist users on a desk by delivering
small tools, stationery, components, and other desk items.

## 📌 Problem Definition

Design a compact, quiet desk assistant robot that delivers small tools and
stationery within 10 seconds to improve workspace efficiency.

The robot uses ultrasonic sensors to detect obstacles and IR sensors to
detect desk edges and prevent falling.

The system features a modular structure that allows wheels or the battery
to be replaced in under 5 minutes.

## 🎯 Objectives

- Deliver requested items within 10 seconds.
- Detect and avoid obstacles.
- Detect desk edges and prevent falls.
- Provide easy user control.
- Maintain a compact design.
- Make the robot easy to maintain.
- Operate quietly.
- Carry small desk items efficiently.

## ⚙️ Functions

- Deliver small tools and stationery.
- Move using motor-driven wheels.
- Detect obstacles using ultrasonic sensors.
- Detect desk boundaries using IR sensors.
- Accept commands through buttons or a simple interface.
- Operate using a rechargeable battery.
- Allow modular replacement of wheels and battery.

## 📏 Design Constraints

| Parameter | Requirement |
|---|---|
| Maximum payload | 500 g |
| Maximum dimensions | 20 × 20 × 15 cm |
| Operating time | Minimum 2 hours |
| Maximum noise | 45 dB at 1 m |
| Empty weight | Maximum 1.5 kg |
| BOM cost | Below ₹3500 |
| Battery | 2S/3S Li-ion |
| Charging | 5V/2A USB-C |
| Item delivery time | Within 10 seconds |
| Maintenance | Wheel/battery replacement within 5 minutes |

## 🔧 Sensors and Components

- Ultrasonic sensors
- IR cliff sensors
- Motor-driven wheels
- Li-ion battery pack
- Motor driver
- Microcontroller
- USB-C charging system
- User control interface

## 🚀 Working Principle

1. The user selects or requests an item.
2. The robot receives the command.
3. The motors move the robot toward the required location.
4. Ultrasonic sensors detect obstacles.
5. IR sensors detect desk edges.
6. The robot avoids obstacles and desk boundaries.
7. The robot reaches the required location.
8. The requested item can then be delivered to the user.

## 🔋 Power System

The robot uses an onboard 2S/3S Li-ion battery pack and supports
recharging through a 5V/2A USB-C port.

## 🛠️ Maintenance

The robot is designed with a modular structure so that worn wheels or
the battery can be replaced quickly.

## 💰 Cost Constraint

The Bill of Materials (BOM) should remain below **₹3500**.

## 📊 Project Status

**Project:** Desk Assistance Robot  
**Version:** 1.3  
**Status:** Design and Development

## 👨‍💻 Future Improvements

- Automatic item identification
- Improved navigation
- Mobile/app control
- Better obstacle avoidance
- Automatic docking and charging
- Increased carrying capacity
- Voice-based commands

---

### 📄 Project Documentation

- [Problem Definition](problem-definition.md)
- [Requirements](requirements.md)
- [Questions and Answers](questions-and-answers.md)

---

## ⭐ Project Goal

To develop an affordable, compact and reliable robotic assistant that
can improve efficiency and convenience while working at a desk.