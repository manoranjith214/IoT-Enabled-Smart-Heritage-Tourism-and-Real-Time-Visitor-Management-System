# IoT-Enabled Smart Heritage Tourism and Real-Time Visitor Management System

## Problem Statement

Forts, temples, museums and monuments receive heavy crowds on weekends, holidays and festival days. Where staff count visitors by hand, check tickets separately and judge crowding by eye, it is hard to know how many people are inside at any moment. This leads to long entrance queues, incomplete entry records, extra work for staff and late action when a site nears its capacity. Overcrowding affects visitor safety, the visit itself and the care of the heritage structure.

## Description

We are building a low-cost IoT prototype for the entrance of a heritage site, in three connected modules:

1. **Visitor counting:** two IR sensors at the entrance are read by an ESP32. Sensor A then B means entry, and B then A means exit. Current visitors = total entries − total exits.
2. **Ticket validation:** the visitor scans an RFID card, which is checked against a list of registered cards. The result is recorded and linked to the entry workflow.
3. **Crowd monitoring:** the ESP32 sends the data over Wi-Fi to a web dashboard, which shows the crowd level and warns staff when the set limit is reached.

The visitor count is an estimate based on movements detected at the monitored entrance. The prototype will first be simulated in Wokwi and then tested with physical hardware in a controlled setup.

## Key Features

- Direction-aware entry and exit counting using two sensors
- RFID ticket validation that accepts registered cards and rejects unregistered ones
- Records of successful and failed card scans, with a rule for repeated scans
- Live dashboard showing entries, exits, current visitors, capacity and last update time
- Low, Medium and High crowd levels based on configurable thresholds
- Warning on the dashboard, with a buzzer or LED, when capacity is reached
- Counting accuracy measured by comparing sensor counts with observed movements

## Technologies Used

- **Microcontroller:** ESP32
- **Hardware:** two IR or break-beam sensors, RC522 RFID reader and cards, buzzer, LEDs
- **Firmware:** Arduino C++
- **Communication:** Wi-Fi
- **Dashboard:** HTML, CSS, JavaScript
- **Data storage:** registered-card list for validation; test data saved as CSV

## Tools Used

- Arduino IDE (programming the ESP32)
- Wokwi (circuit simulation)
- Serial Monitor (testing and debugging)
- Git and GitHub (version control)

## Team Members

| Name         | Roll Number | Role                                  |
|--------------|-------------|---------------------------------------|
| Kirubakaran  | 7376242AD203 | Sensor circuit and ESP32 setup        |
| Madhan       | 7376242AD182 | Counting algorithm and accuracy tests |
| Jayseelan    | 7376242AD188 | RFID hardware and card reading        |
| Sanjay       | 7376242AD289 | Ticket validation and entry records   |
| Pavithra     | 7376242AD244 | Dashboard design and visitor display  |
| Manoranjith  | 7376242AD214 | Data integration, alerts and testing  |

## How to Run

These are the planned setup steps. They will be updated as the code is added.

1. Clone this repository, or download it as a ZIP from GitHub.
2. Install Arduino IDE, add the ESP32 board package, and install the `MFRC522` library for the RFID reader.
3. Connect the two IR sensors, RC522 reader, buzzer and LEDs to the ESP32. Power the RC522 from 3.3 V.
4. Open the ESP32 sketch and enter the Wi-Fi name, password, registered card IDs and maximum capacity. Do not upload your real Wi-Fi password to GitHub.
5. Select the ESP32 board and port, then upload the sketch.
6. Open the Serial Monitor to check sensor readings and card scans.
7. Connect the laptop to the same Wi-Fi network and open the dashboard in a browser.
8. Test entry, exit, a registered card, an unregistered card and the capacity warning.

For simulation without hardware, create an ESP32 project on [Wokwi](https://wokwi.com/), use push buttons in place of the IR sensors, and run the counting code.
