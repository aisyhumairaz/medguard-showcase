<p align="center"><img src="docs/cover.png" alt="doseLyn — smart medication box" width="100%"></p>

# doseLyn — IoT Smart Medication Reminder Box

> **Portfolio showcase.** Source code is private; a live walkthrough or code review is available on request.

**Type:** Final Year Project, Universiti Malaysia Pahang Al-Sultan Abdullah (UMPSA)  
**Role:** Solo developer — hardware, firmware, backend, mobile app and testing  
**Period:** 2026 – present (ongoing)  
**Status:** Working prototype (ESP32 smart box + Laravel API + Flutter app + LynBot AI assistant)  
**Note:** Previously named MedGuard, so the repository link and some older images still use that name.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP_8.2-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white)
![WebSocket](https://img.shields.io/badge/Laravel_Reverb-WebSocket-6C3BAA?style=flat)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)

## The problem

Many patients, especially older adults, forget doses or are not sure whether they already took them. Reminder apps only know that a notification was sent, not whether the pill actually left the box. Family members who help with medication usually have no way to check from afar.

## The idea

doseLyn puts the pill container on a **load cell**. When the weight drops by at least one dose during the dose window, the backend marks that dose as **Taken** and tells the patient and their linked caregivers in real time. A motion sensor stops false readings when the box is picked up or carried around.

## Key features

| Feature | What it does |
|---|---|
| Dose detection by weight | ESP32 + HX711 load cell; a pending dose becomes *Taken* only when the weight drop reaches the dose threshold inside its time window |
| Movement guard | MPU6050 marks the box *unstable* after 5 s of movement; weight is ignored and the patient is asked to put the box on a flat surface |
| Pill calibration | Per-medicine empty and per-pill weight, so the app can show **pills left** and warn on low stock |
| Smart reminders & auto-Missed | Scheduler runs every minute: reminders, marking overdue doses as *Missed*, and flagging boxes that went offline |
| Caregiver linking | Invite code, relationship, linked-patient dashboard, dose nudges and missed-dose alerts |
| Missed-dose insights | Nightly rule-based analysis scores which weekday/time slots a patient tends to miss |
| **LynBot AI assistant** | Answers patient and caregiver questions such as "Which doses did I miss this week?" in Malay or English, using the recorded dose data |
| Doctor appointments | Upcoming visits, reminders and attached letters, shared with linked caregivers |
| Family messages | Simple chat between a patient and each linked caregiver |
| Live updates | Laravel Reverb WebSocket pushes changes to the app, with slow polling as a fallback |

## Screenshots

<p>
  <img src="docs/screenshots/01-patient-home.png" width="30%" alt="Patient home">
  <img src="docs/screenshots/02-medicines.png" width="30%" alt="Medicines list">
  <img src="docs/screenshots/03-smart-box.png" width="30%" alt="Smart Box status">
</p>
<p><img src="docs/screenshots/04-lynbot.png" width="30%" alt="LynBot answering questions about the next dose and missed doses"></p>
<p><img src="docs/screenshots/05-hardware-prototype.jpg" width="45%" alt="Hardware prototype: ESP32, HX711 and load cell under the pill box"></p>

*First three screens are from the PSM1 prototype (July 2026); the LynBot screen is from December 2026. All use demo data. Hardware: ESP32 + HX711 + load cell under the pill container.*

## LynBot: the AI assistant

LynBot is a chat assistant inside the app, built with the Claude API. It explains what the system has recorded. It does not detect doses and does not give medical advice.

**How a question is answered**

1. The app sends the question to the Laravel backend. The API key stays on the server.
2. Claude chooses from a small set of read-only tools: doses, medicines, appointments, box status and missed-dose insights. Caregivers also have a tool that lists their linked patients.
3. The backend runs the tool for the person asking, and the model writes a short answer from that data.

**Safeguards**

| Risk | What the system does |
|---|---|
| Seeing another patient's data | The backend, not the model, checks access on every tool call. Patients see only their own records; caregivers see only linked patients |
| Invented answers | The prompt tells the model to look facts up with the tools and to say so when the data is not there |
| Medical advice | LynBot is told not to advise starting, stopping or changing a dose, and to refer those questions to a doctor or pharmacist |
| Unwanted changes | Every tool is read-only, so LynBot cannot mark doses or edit medicines |
| Privacy | Users must agree before using LynBot. Withdrawing consent deletes the chat, and saving history can be turned off |
| Service problems | Connection errors, rate limits and key errors return a plain message instead of a crash |

Users can also set the assistant's name, tone, answer length and language.

## System design

*These diagrams were drawn before the rename and before LynBot and appointments were added.*

**System architecture**  
![System architecture](docs/diagrams/01-system-architecture.png)

**Use case diagram**  
![Use case diagram](docs/diagrams/02-use-case.png)

**Entity relationship diagram**  
![ERD](docs/diagrams/03-erd.png)

**Activity diagram — dose detected by weight**  
![Activity diagram](docs/diagrams/04-activity-dose-detection.png)

*Editable `.drawio` files are in [`docs/diagrams`](docs/diagrams) (open with [app.diagrams.net](https://app.diagrams.net)).*

## Engineering highlights

- **Trust only stable weight.** Each reading carries a `stable` / `unstable` status from the MPU6050. The backend compares new readings only with the last *stable* reading, and the first stable reading after a movement period becomes the new baseline. This stops a lifted or shaken box from creating fake doses.
- **Dose windows, not just weight drops.** A weight drop marks a dose as taken only when there is a pending dose inside its window. Pills removed again soon after a dose trigger a possible double-dose notice instead of a second *Taken*.
- **Device authentication.** The box sends a device ID and device key; only a box paired to an account can post readings. User requests use Laravel Sanctum tokens.
- **Real-time with a fallback.** Laravel Reverb broadcasts dose and alert events on per-user channels. The app keeps slow polling for when the WebSocket drops, so the UI never goes stale.
- **Background jobs on a schedule.** Reminders, auto-Missed and offline checks run every minute; adherence analysis runs nightly at 00:30.
- **Tested backend.** 181 PHPUnit tests across 23 test files cover dose accuracy, device stability, calibration, security, realtime events, insights, messaging, appointments and LynBot (including a check that a caregiver cannot read an unlinked patient).
- **Secrets stay out of git.** `.env` and the firmware `secrets.h` are ignored; templates are provided instead.

**By the numbers (counted from the code):** 78 API routes · 15 application tables (29 migrations) · 15 Eloquent models · 7 service classes · 32 Flutter screens in 14 feature modules.

## Tech stack

| Layer | Technology |
|---|---|
| Hardware | ESP32 (ESP32-WROOM), load cell + HX711, MPU6050 accelerometer/gyro |
| Firmware | Arduino C++ (HX711, WiFi, HTTPClient, ArduinoJson, Preferences) |
| Backend | Laravel 12 (PHP 8.2), Laravel Sanctum, Laravel Reverb, Laravel Scheduler |
| AI assistant | Claude API with tool use, through the Anthropic PHP SDK |
| Database | MySQL |
| Mobile app | Flutter, Riverpod, go_router, Dio, flutter_local_notifications, workmanager, web_socket_channel |
| Testing | PHPUnit feature tests |
| Method | Rapid Application Development (RAD) |

## How I used AI tools while building this

I used an AI coding assistant (Claude Code) as a **pair-programmer**: for boilerplate, refactoring suggestions, debugging help and drafting tests. The requirements, system design, database design, hardware setup and the final decisions are my own work. I reviewed and tested every change on the real device before keeping it.

Separately, the product has its own generative-AI feature: LynBot, which calls the Claude API. Dose detection stays sensor-based, and the "missed-dose insights" are rule-based statistics computed from dose history, not AI.

## Contact

**Aisyah Humairaa binti Abdul Aziz** — Software Engineering student, UMPSA  
Email: aisyahhumairaa287@gmail.com  
LinkedIn: [linkedin.com/in/aisyah-humairaa-9888581a6](https://www.linkedin.com/in/aisyah-humairaa-9888581a6)

© 2026 Aisyah Humairaa binti Abdul Aziz. Shared for portfolio viewing only; all rights reserved.
