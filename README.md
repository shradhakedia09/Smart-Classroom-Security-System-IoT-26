# Smart Classroom Security System

An IoT-based centralized classroom access control system built using ESP32 microcontrollers, RFID authentication, MQTT communication, and a web-based admin dashboard.

The system enables secure access to multiple classrooms while providing real-time monitoring, occupancy tracking, remote administration, and offline operation.

**Demo Video** : https://drive.google.com/file/d/1jSuslkR8HTzqzGGQgfyT4EnCNIollzkB/view?usp=sharing
---

## Project Overview

Traditional classroom locks provide no centralized control, occupancy information, or audit trail.

This project transforms every classroom door into an independent smart access unit connected to a central dashboard. Each door authenticates users using RFID cards, automatically controls door movement, tracks room occupancy, and synchronizes events with a central server.

The system is designed with reliability in mind and continues functioning even during network outages through local authorization and log synchronization.

---

## Key Features

* RFID-based secure access control
* Dual RFID readers (Entry & Exit)
* Automatic door locking and unlocking
* Real-time occupancy counting using IR sensors
* Centralized web dashboard
* Remote door control
* MQTT-based communication
* Offline mode with local authorization
* EEPROM-based credential storage
* Real-time event logging
* Anti-crush safety mechanism
* Emergency unlock support
* Multi-door scalable architecture

---

## System Architecture

```
RFID Readers
      │
      ▼
    ESP32
      │
      ▼
 MQTT Communication
      │
      ▼
 Central Server
      │
      ▼
 Admin Dashboard
```

Each classroom operates independently while continuously communicating with the central server.

---

## Hardware Components

* ESP32
* RFID Readers (2 per door)
* Servo Motor
* Solenoid Lock
* Relay Module
* IR Sensors
* Reed Switch
* Push Button
* LEDs
* Buzzer
* 12V Power Supply

---

## Software Stack

* ESP32 (Arduino Framework)
* MQTT
* Node.js Backend
* Web Dashboard
* EEPROM Storage
* WiFi Communication

---

## Working

1. Student scans RFID card.
2. ESP32 verifies authorization.
3. Door unlocks.
4. Servo opens the door.
5. IR sensors determine entry/exit direction.
6. Occupancy count updates.
7. Door closes automatically.
8. Door locks after reed-switch confirmation.
9. Event is logged on the dashboard.

---

## Safety Features

* Anti-crush door detection
* Emergency exit button
* Offline authorization
* Automatic log synchronization
* Fail-safe unlocking during power failure

---

## Future Improvements

* Face Recognition
* Mobile App
* Attendance Integration
* Analytics Dashboard
* Cloud Deployment
* Role-Based Access Control

---

## Repository Structure

```
├── firmware/
├── dashboard/
├── backend/
├── hardware/
├── images/
├── README.md
```

---
## Authors

Shradha Kedia
Suhaan Dabra
Suravaram Pranay Reddy
Jishnu Madhav
