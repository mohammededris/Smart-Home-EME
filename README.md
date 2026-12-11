# Smart Home EME

An ESP32-based smart home system with door access control, environmental monitoring, safety alarms, and AI-assisted person detection.

## Features

- **Door control:** RFID and keypad authentication, remote unlock commands, and automatic relocking
- **Environmental monitoring:** temperature, humidity, CO level, flame detection, and distance measurement
- **Local safety:** flame and CO alarms continue to operate without Wi-Fi
- **Two-board communication:** ESP-NOW exchanges sensor data and events between the ESP32 boards
- **Blynk dashboard:** remote monitoring and controls over Wi-Fi
- **AI person detection:** YOLO11 with motion gating, tracking, and debounce
- **Live camera stream:** password-protected MJPEG stream with Raspberry Pi Camera or PC webcam support

## System Overview

```text
                         +----------------------+
 PC camera or           |  person_detector.py  |
 Raspberry Pi Camera -->|  YOLO11 + tracking   |
                         +----------+-----------+
                                    | Blynk V20
                                    v
+----------------+  ESP-NOW   +----------------------+
| Door Board     |<---------->| Environment Board    |
| LCD, keypad,   |            | DHT11, CO, flame,    |
| RFID, PIR,     |            | ultrasonic, LED,     |
| servo          |            | buzzer, LDR          |
+----------------+            +----------------------+
        |                              |
        +---------- Wi-Fi / Blynk -----+
```

## Repository Layout

| Path                          | Description                                                                  |
| ----------------------------- | ---------------------------------------------------------------------------- |
| `door_board/door_board.ino`   | Door, RFID, keypad, PIR, servo, LCD, ESP-NOW, and Blynk firmware             |
| `env_board/env_board.ino`     | Sensors, alarms, RGB LED, buzzer, ESP-NOW, and Blynk firmware                |
| `person_detector.py`          | PC/Pi camera capture, YOLO person detection, MJPEG stream, and Blynk updates |
| `yolo11n.pt`                  | YOLO11 Nano model weights                                                    |
| `CODEBASE_LINE_BY_LINE.md`    | Detailed code walkthrough                                                    |
| `esp32_smart_home_project.md` | Project and wiring reference                                                 |
| `SMART_HOME_PRESENTATION.md`  | Presentation notes                                                           |

## Hardware

### Door board

- ESP32
- 16x2 I2C RGB LCD
- 4x4 keypad
- MFRC522 RFID reader
- PIR motion sensor
- SG90 servo motor

### Environment board

- ESP32
- DHT11 temperature/humidity sensor
- Gravity analog CO sensor
- Analog flame sensor
- HC-SR04 ultrasonic sensor
- HW-478 RGB LED
- Passive buzzer
- LDR/photoresistor

### AI camera

- Raspberry Pi 4 recommended, or a Windows/Linux PC with a webcam
- Raspberry Pi Camera module for the Pi setup

## ESP32 Setup

1. Install Arduino ESP32 core 3.x.
2. Install these libraries:
   - Blynk
   - DFRobot_RGBLCD1602
   - Keypad
   - MFRC522
   - ESP32Servo
   - DHT sensor library
   - Adafruit Unified Sensor
3. Open `door_board/door_board.ino` and update the Wi-Fi credentials, valid PIN, RFID UIDs, and Blynk configuration.
4. Open `env_board/env_board.ino` and update the Wi-Fi credentials, sensor thresholds, and Blynk configuration.
5. Upload each sketch to the appropriate ESP32 board.
6. Use the Serial Monitor to calibrate the CO, flame, LDR, and ultrasonic readings.

> [!IMPORTANT]
> Do not commit real Wi-Fi passwords, Blynk auth tokens, or RFID credentials. Replace any credentials already committed with fresh values before publishing or deploying the project.

## Blynk Datastreams

The environment board publishes the following values:

| Virtual pin | Value               |
| ----------- | ------------------- |
| V0          | Temperature         |
| V1          | Humidity            |
| V2          | CO reading          |
| V3          | Flame reading       |
| V4          | Distance level: 0-3 |
| V5          | System state        |
| V6          | Active alarm        |
| V7          | Approach status     |
| V8          | Silenced status     |
| V11         | Distance text       |

Create the Blynk datastreams before testing the dashboard. The AI camera also updates **V20** with `1` when a person is present and `0` otherwise.

## AI Camera Setup

The Python program supports a PC webcam and a Raspberry Pi camera.

### Install on Windows/Linux

Create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install ultralytics opencv-python flask requests
```

Linux/macOS:

```bash
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install ultralytics opencv-python flask requests
```

Run with a PC webcam:

```bash
python person_detector.py --camera pc
```

Optional webcam preview:

```bash
python person_detector.py --camera pc --preview
```

### Install on Raspberry Pi 4

Use Raspberry Pi OS 64-bit with the camera ribbon cable connected.

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y python3-venv python3-picamera2 python3-flask python3-requests
rpicam-hello --list-cameras
```

Create a virtual environment that can use the apt-installed Raspberry Pi packages:

```bash
python3 -m venv --system-site-packages ~/person-env
source ~/person-env/bin/activate
python3 -m pip install ultralytics
python3 -m pip install "numpy<2"
```

Keep `yolo11n.pt` next to `person_detector.py`, or pass another model with `--model`.

```bash
python3 person_detector.py --camera picam --enable-blynk
```

## Blynk Person Detection

Set a device token through an environment variable when Blynk notifications are enabled.

Windows PowerShell:

```powershell
$env:BLYNK_AUTH_TOKEN="your-device-token"
python person_detector.py --camera pc --enable-blynk
```

Linux/Pi:

```bash
export BLYNK_AUTH_TOKEN="your-device-token"
python3 person_detector.py --camera picam --enable-blynk
```

To update multiple Blynk devices, separate their tokens with commas:

```bash
export BLYNK_TOKENS="token-one,token-two"
```

The detector sends V20 only on presence changes and sends a keep-alive while a person remains detected. Use the dashboard device that owns V20 as the target.

## Camera Stream

The default stream is available at:

```text
http://localhost:8000/
```

The default credentials are configured in `person_detector.py`:

- Username: `camera`
- Password: `change-me`

Change the stream credentials before deployment. On another device, replace `localhost` with the camera computer's IP address.

> [!WARNING]
> The stream is only HTTP and is not intended for direct internet exposure. Use a VPN such as Tailscale if remote access is required. Do not forward port 8000 through a router.

## Detection Tuning

Core values are near the top of `person_detector.py`:

| Setting               | Default | Purpose                              |
| --------------------- | ------: | ------------------------------------ |
| `IMGSZ`               |     320 | YOLO input size                      |
| `CONFIDENCE`          |     0.5 | Minimum person confidence            |
| `HIT_WINDOW`          |       5 | Frames in the debounce window        |
| `HITS_NEEDED`         |       3 | Frames needed to confirm presence    |
| `CLEAR_AFTER_SECONDS` |     5.0 | Delay before reporting disappearance |
| `KEEPALIVE_SECONDS`   |    30.0 | Blynk refresh interval               |

## Command-Line Options

```text
--camera {pc,picam}       Camera source
--camera-index INDEX      OpenCV webcam index
--model PATH              YOLO model path
--no-motion-gate          Run inference on every frame
--enable-blynk            Enable Blynk V20 updates
--preview                 Show a local OpenCV window
```

Examples:

```bash
python person_detector.py --camera pc --camera-index 1 --preview
python person_detector.py --camera picam --no-motion-gate --enable-blynk
```

## Troubleshooting

| Problem                      | Recommended check                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| Camera not detected          | Confirm webcam access or run `rpicam-hello --list-cameras` on Pi                            |
| `ultralytics` or NumPy error | Recreate the virtual environment and install supported versions                             |
| YOLO is slow                 | Lower `IMGSZ`, for example to 256                                                           |
| Missing detections           | Lower `CONFIDENCE`, such as to 0.4                                                          |
| False detections             | Raise `CONFIDENCE`, such as to 0.6                                                          |
| ESP32 cannot connect         | Verify Wi-Fi credentials and Blynk token                                                    |
| ESP-NOW packets missing      | Keep the boards on compatible Wi-Fi channels and verify they use matching packet structures |
| Sensor values look incorrect | Check wiring, ADC thresholds, and Serial Monitor calibration output                         |

## Safety Notes

The local door and alarm logic is designed to operate independently of the internet. Wi-Fi and Blynk remain optional for remote control and dashboard features, but the CO/flame thresholds and connected hardware must be calibrated and tested carefully before relying on the system for real safety monitoring.

## Additional Documentation

- [Code walkthrough](CODEBASE_LINE_BY_LINE.md)
- [Project and wiring guide](esp32_smart_home_project.md)
- [Presentation notes](SMART_HOME_PRESENTATION.md)

## Contributors

- Mohammed Hazem
- Omar Mohammed Hussein
- Habiba Mohamed Adly
- Yahia Ahmed Shaheen
- Mohamed Ahmed Hamed
