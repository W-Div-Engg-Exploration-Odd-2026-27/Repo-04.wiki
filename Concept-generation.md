<html>
<body>
<!--StartFragment--><!--try--><!--try-b--><!--comp--><!--comp--><!--comp--><html><head></head><body><div><!----><!----><!--if--><!--if--><!--if--><!----><!--if--><div><!--comp--><!--for--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->Yes. If you want the <!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->GitHub preview to look like the tables and sections you created<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if-->, use this as your <!--/if--><!--/it--><!--it--><code><!--comp--><!--for--><!--it--><!--if-->README.md<!--/if--><!--/it--><!--/for--><!--/comp--></code><!--/it--><!--it--><!--if--> file.<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><!--if--><!--if--><!--if--><!--if--><!--if--><!--if--><!--switch--><!--comp--><pre><!--comp--><!--for--><!--it--><code><!--comp--><!--for--><!--it--><!--if--># TEAM 4 — SMART DESK ROBOT

---

## Activity 1 — Functions from User Perspective

| Serial No. | Functions from User Perspective | Functions from Designer Perspective |
|:---:|---|---|
| 1 | Tell the time | Add a real-time clock module/software |
| 2 | Set alarms | Program an alarm and buzzer system |
| 3 | Set reminders | Develop reminder scheduling software |
| 4 | Get weather information | Connect to weather API and display data |
| 5 | Control desk lights | Add relay/LED control circuitry |
| 6 | Adjust volume | Add buttons or software volume control |
| 7 | Play music | Add speaker and audio playback module |
| 8 | Answer simple questions | Integrate a voice assistant/AI system |
| 9 | Give voice commands | Add microphone and speech-recognition software |
| 10 | Respond to user | Add speaker and text-to-speech system |
| 11 | Display information | Add an LCD/OLED/touchscreen display |
| 12 | Detect objects on the desk | Add an ultrasonic/IR/camera sensor |
| 13 | Avoid obstacles | Program sensors for obstacle detection |
| 14 | Move around the desk | Add motors, wheels, and motor drivers |
| 15 | Follow a person | Use camera/sensors and tracking software |
| 16 | Monitor room temperature | Add a temperature sensor |
| 17 | Detect poor lighting | Add an LDR/light sensor |
| 18 | Detect unusual desk conditions | Combine appropriate sensors and monitoring logic |
| 19 | Operate safely | Add emergency stop, safe motor limits, and fault detection |

---

# Activity 3 — Morphological Chart

| Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
|:---:|---|---|---|---|---|
| 1 | User input | Push button | Touchscreen | Voice command | Mobile app |
| 2 | Display information | LCD | OLED | LED display | 7-segment display |
| 3 | Give alerts | Buzzer | Speaker | LED indicator | Vibration motor |
| 4 | Detect environment | Ultrasonic sensor | IR sensor | LDR sensor | Camera |
| 5 | Move robot | DC motor | Servo motor | Stepper motor | Wheel mechanism |
| 6 | Power supply | Battery | Power bank | USB supply | Rechargeable battery |
| 7 | Provide time and date | RTC module | Smartphone | Internet clock | Microcontroller clock |

---

# Concept Design

| Serial No. | Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 |
|:---:|---|---|---|---|---|
| 1 | User input | Push buttons | Touchscreen | Voice command | Mobile app |
| 2 | Display information | LCD | OLED | TFT display | LED display |
| 3 | Give notifications | Buzzer | Speaker | LED indicator | Vibration motor |
| 4 | Detect objects | IR sensor | Ultrasonic sensor | Camera | Proximity sensor |
| 5 | Measure environment | LDR + LM35 | DHT11 | DHT22 | BME280 |
| 6 | Move on desk | DC motors | Servo motors | Stepper motor | Wheel mechanism |
| 7 | Power the robot | Battery pack | Rechargeable Li-ion | Power bank | USB supply |

---

# Activity 2 — Function Tree

<!--/if--><!--/it--><!--/for--><!--/comp--></code><!--/it--><!--/for--><!--/comp--></pre><!--/comp--><!--/switch--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->┌─────────────────────────┐ │     SMART DESK ROBOT    │ └────────────┬────────────┘ │ ┌───────────────────────┼───────────────────────┐ │                       │                       │ ▼                       ▼                       ▼ ┌────────────────┐      ┌────────────────┐      ┌────────────────┐ │ User Interaction│      │  Environment   │      │ Robot Movement │ └───────┬────────┘      │   Monitoring   │      └───────┬────────┘ │               └───────┬────────┘              │ ┌─────┼─────┐           ┌─────┼─────┐          ┌──────┼──────┐ │     │     │           │     │     │          │      │      │ ▼     ▼     ▼           ▼     ▼     ▼          ▼      ▼      ▼ Input  Output Voice      Light  Temp. Objects    Motors Wheels Drivers │     │     │           │     │     │ ▼     ▼     ▼           ▼     ▼     ▼ Buttons LCD   Mic          LDR   LM35   IR Touch   OLED  AI                 DHT11  Ultrasonic Voice   Speaker                 DHT22   Camera App     Buzzer                  BME280<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->┌─────────────────────────┐ │    SMART FUNCTIONS     │ └────────────┬────────────┘ │ ┌────────────────────────┼─────────────────────┐ │                        │                     │ ▼                        ▼                     ▼ Time &amp; Date             Reminders             Weather │                        │                     │ ▼                        ▼                     ▼ RTC                   Alarms               Weather API<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->┌───────────────────────┼──────────────────────┐ │                       │                      │ ▼                       ▼                      ▼ Music                 AI Assistant              Safety │                       │                      │ ▼                       ▼                      ▼ Speaker              Voice Commands        Emergency Stop Obstacle Detection Motor Limits Fault Detection<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><!--if--><!--if--><!--if--><!--if--><!--if--><!--if--><!--switch--><!--comp--><pre><!--comp--><!--for--><!--it--><code><!--comp--><!--for--><!--it--><!--if-->
---

# System Block Diagram

<!--/if--><!--/it--><!--/for--><!--/comp--></code><!--/it--><!--/for--><!--/comp--></pre><!--/comp--><!--/switch--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->┌───────────────────────┐ │     SMART DESK ROBOT  │ └───────────┬───────────┘ │ ┌──────────────────────────┼──────────────────────────┐ │                          │                          │ ▼                          ▼                          ▼ ┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐ │  USER INTERFACE │        │     SENSORS     │        │    MOVEMENT     │ ├─────────────────┤        ├─────────────────┤        ├─────────────────┤ │ Push Buttons    │        │ Ultrasonic      │        │ DC Motors       │ │ Touchscreen     │        │ IR Sensor       │        │ Servo Motors    │ │ Microphone      │        │ LDR             │        │ Motor Driver    │ │ Mobile App      │        │ Temperature     │        │ Wheels          │ └────────┬────────┘        │ Camera          │        └────────┬────────┘ │                 └────────┬────────┘                 │ │                          │                          │ └──────────────────────────┼──────────────────────────┘ │ ▼ ┌───────────────────────┐ │    MICROCONTROLLER    │ │     / PROCESSOR       │ └───────────┬───────────┘ │ ┌──────────────────┼──────────────────┐ │                  │                  │ ▼                  ▼                  ▼ ┌──────────────┐   ┌──────────────┐   ┌──────────────┐ │ LCD / OLED   │   │   SPEAKER    │   │ BUZZER / LED │ │   DISPLAY    │   │              │   │              │ └──────────────┘   └──────────────┘   └──────────────┘<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><!--if--><!--if--><!--if--><!--if--><!--if--><!--if--><!--switch--><!--comp--><pre><!--comp--><!--for--><!--it--><code><!--comp--><!--for--><!--it--><!--if-->
---

# Project Functions

<!--/if--><!--/it--><!--/for--><!--/comp--></code><!--/it--><!--/for--><!--/comp--></pre><!--/comp--><!--/switch--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/it--><!--it--><div>
Category | Functions
-- | --
🕐 Time | Tell time, provide date and time
⏰ Alerts | Set alarms and reminders
🌦️ Weather | Get and display weather information
💡 Lighting | Detect poor lighting and control desk lights
🔊 Audio | Adjust volume and play music
🎤 Voice | Accept voice commands and answer questions
🖥️ Display | Display time, weather, reminders and other information
👁️ Detection | Detect objects and desk conditions
🚗 Movement | Move around the desk and follow a person
🌡️ Monitoring | Monitor room temperature and lighting
🛡️ Safety | Avoid obstacles and operate safely

</div><!--/it--><!--it--><hr><!--/it--><!--it--><h1><!--comp--><!--for--><!--it--><!--if-->Project Workflow<!--/if--><!--/it--><!--/for--><!--/comp--></h1><!--/it--><!--it--><!--if--><!--if--><!--if--><!--if--><!--if--><!--if--><!--switch--><!--comp--><pre><!--comp--><!--for--><!--it--><code><!--comp--><!--for--><!--it--><!--if-->             START
               │
               ▼
       ┌─────────────────┐
       │ Initialize Robot│
       └────────┬────────┘
                │
                ▼
       ┌─────────────────┐
       │ Read User Input  │
       └────────┬────────┘
                │
        ┌───────┼────────┐
        │       │        │
        ▼       ▼        ▼
      Voice   Button   Touch/App
        │       │        │
        └───────┼────────┘
                │
                ▼
       ┌─────────────────┐
       │ Process Command │
       └────────┬────────┘
                │
       ┌────────┼─────────┐
       │        │         │
       ▼        ▼         ▼
     Display   Audio    Movement
       │        │         │
       └────────┼─────────┘
                │
                ▼
       ┌─────────────────┐
       │ Read Sensors    │
       └────────┬────────┘
                │
                ▼
       ┌─────────────────┐
       │ Safety Check    │
       └────────┬────────┘
                │
                ▼
       ┌─────────────────┐
       │ Continue / Stop │
       └─────────────────┘
<!--/if--><!--/it--><!--/for--><!--/comp--></code><!--/it--><!--/for--><!--/comp--></pre><!--/comp--><!--/switch--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/it--><!--it--><hr><!--/it--><!--it--><h1><!--comp--><!--for--><!--it--><!--if-->Conclusion<!--/if--><!--/it--><!--/for--><!--/comp--></h1><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->The <!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Smart Desk Robot<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> combines multiple functions such as voice interaction, time management, weather information, environmental sensing, desk-light control, music playback, object detection, autonomous movement, and safety monitoring.<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->The morphological chart and concept design help identify different engineering solutions for each subfunction and provide a structured approach for selecting the final robot design.<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><hr><!--/it--><!--it--><h2><!--comp--><!--for--><!--it--><!--if-->TEAM 5<!--/if--><!--/it--><!--/for--><!--/comp--></h2><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Project:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> Smart Desk Robot<!--/if--><!--/it--><!--it--><!--if-->
<!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Activity:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> Functional Analysis, Morphological Chart &amp; Concept Design<!--/if--><!--/it--><!--it--><!--if-->
<!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Team:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> TEAM 5<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><!--if--><!--if--><!--if--><!--if--><!--if--><!--if--><!--switch--><!--comp--><pre><!--comp--><!--for--><!--it--><code><!--comp--><!--for--><!--it--><!--if-->
Save the file specifically as **`README.md`** and GitHub will automatically render the tables, headings, diagrams, and formatting in the preview.<!--/if--><!--/it--><!--/for--><!--/comp--></code><!--/it--><!--/for--><!--/comp--></pre><!--/comp--><!--/switch--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/it--><!--/for--><!--/comp--></div><!--comp--><!--/comp--><!----><!--/if--><!----><!--/if--><!--/if--><!--/if--><!----><!----><!--for--><!--/for--></div><!----><!--/comp--><!--/comp--><!--/comp--><!--/try-b--><!--/try--><!----></body></html><!--EndFragment-->
</body>
</html>