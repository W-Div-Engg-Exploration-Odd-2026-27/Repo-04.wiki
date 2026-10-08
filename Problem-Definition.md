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
| 4 | How does the robot move? | Moves across the required working area | — | ✅ | — |
| 5 | What is the maximum payload the robot can carry? | Up to 500 grams | — | — | ✅ |
| 6 | What are the maximum physical dimensions of the robot? | Footprint cannot exceed 20cmx20cmx15cm | — | — | ✅ |
| 7 | How does the robot detect obstacles? | Detects and responds to obstacles in its path | ✅ | — | — |
| 8 | How does the robot detect avoid falling off edges? | Detects boundaries and avoids crossing them | ✅ | — | — |
| 9 | How long must the robot operate on a single battery charge? | Minimum 2 hours of continuous operation | — | — | ✅ |
| 10 | What is the goal regrading user reach time? | Deliver requested tools within 10 seconds across a standard desk surface | ✅ | — | — |
| 11 | What is the maximum allowable operational noise level? | Noise must not exceed 45dB measured at 1-meter distance | — | — | ✅ |
| 12 | How is the system powered? | Operates using a rechargeable power source | — | ✅ | — |
| 13 | How is the system recharged? | Recharged through a standard charging connection | — | ✅ | — |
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

-