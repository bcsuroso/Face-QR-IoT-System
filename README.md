# IoT Biometric Attendance

**A touchless door that opens only when your face and your QR code agree.**

![ESP8266](https://img.shields.io/badge/ESP8266-firmware-blue)
![Python](https://img.shields.io/badge/Python-OpenCV%20%2B%20dlib-3776AB?logo=python&logoColor=white)
![Node-RED](https://img.shields.io/badge/Node--RED-flow-8F0000?logo=nodered&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-log-DD2C00?logo=firebase&logoColor=white)

An ultrasonic sensor notices someone at the door and wakes the camera. Python recognises the face, then gives that person five seconds to show a matching QR code. If both match, a servo opens the gate and the visit is logged to Firebase.

<p align="center"><img src="assets/dashboard.png" width="480" alt="Node-RED dashboard with today's total, user activity, a seven day trend and the latest entries"></p>

## How it works

```mermaid
flowchart TD
    A[HC-SR04 sensor<br/>on ESP8266] -->|distance over MQTT| B[Node-RED]
    B -->|closer than 15 cm| C[Python<br/>face recognition]
    C -->|known face| D{QR code matches<br/>within 5 s?}
    D -->|no| C
    D -->|yes| B2[Node-RED]
    B2 -->|open| E[Servo gate]
    B2 -->|name, time, place| F[(Firebase)]
    F --> G[Dashboard]
```

| Part | File | Job |
|---|---|---|
| Firmware | `main_absensi.ino` | Reads the distance sensor and moves the servo |
| Recognition | `main.py` | HOG face detection, dlib face encoding, QR check |
| Logic and dashboard | `Node-RED.json` | Trigger, result handling, Firebase, charts |

## Test results

From the prototype tests described in the [paper](IoT_Biometric_Attendance_Technical_Paper.pdf):

| Test | Result |
|---|---|
| Face and QR check, 10 registered users, one attempt each | All verified correctly in the end. One face was first mistaken for another user, and the QR check kept the gate closed until it was corrected |
| Camera start | About 4 seconds |
| Face check to open gate | About 2 seconds |

## Run it

1. Flash the ESP8266. Copy `secrets.example.h` to `secrets.h`, fill in your WiFi and MQTT broker address, then upload `main_absensi.ino`.
2. Install the Python packages with `pip install -r requirements.txt`.
3. In `main.py`, set `path_folder_wajah` to a folder of face photos named `Name_1.jpg`. The QR code of each person contains the same `Name`.
4. Import `Node-RED.json` into Node-RED, add your own Firebase config, set your MQTT broker address, and update the path in the "Bangunkan System" node.
5. Start an MQTT broker on port 1883, then run `python main.py`.

## Limitations

- There is no liveness detection yet, so a printed photo together with a copied QR code could fool the system.
- The QR code is static and holds only the user's name.
- Recognition runs on a laptop and is sensitive to lighting and face angle.
