<div align="center">

# 🚗 Early Warning System for Brake Disc Heat Detection

**An IoT system that monitors brake disc temperature in real time and warns the rider before the brakes overheat.**

[![Platform](https://img.shields.io/badge/Platform-ESP8266-blue?logo=espressif)](https://www.espressif.com/en/products/socs/esp8266)
[![Arduino](https://img.shields.io/badge/Arduino-IDE-00979D?logo=arduino&logoColor=white)](https://www.arduino.cc/en/software)
[![Blynk](https://img.shields.io/badge/Blynk-IoT-23C48E)](https://blynk.io/)
[![Sensor](https://img.shields.io/badge/Sensor-MLX90614-orange)](https://www.melexis.com/en/product/MLX90614/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Hardware](#-hardware)
- [Wiring](#-wiring)
- [Software Requirements](#-software-requirements)
- [Installation & Setup](#-installation--setup)
- [Blynk Configuration](#-blynk-configuration)
- [Configuration Reference](#%EF%B8%8F-configuration-reference)
- [How It Works](#-how-it-works)
- [Serial Monitor Output](#-serial-monitor-output)
- [Troubleshooting](#-troubleshooting)
- [Project Structure](#-project-structure)
- [Roadmap](#-roadmap)
- [Security Notice](#-security-notice)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)

---

## 📌 Overview

Hard or repeated braking can make a brake disc overheat. The result is **brake fade**: braking gets weaker, pads and discs wear faster, and in the worst case the brakes fail.

This project uses a **contactless infrared sensor (MLX90614)** to measure the brake disc temperature continuously. The readings are processed on an **ESP8266**, which does two things with them:

1. **Local alert:** a buzzer sounds as soon as the disc goes above a safe temperature threshold.
2. **Remote monitoring:** the readings stream to the **Blynk IoT** platform, where you can see them live on a smartphone dashboard.

The hardware is low-cost, small, and easy to fit to a motorcycle or car.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🌡️ **Contactless sensing** | Infrared measurement, so nothing touches the spinning disc |
| ⏱️ **Real-time monitoring** | Takes a new reading and uploads it every 10 seconds |
| 🎯 **Calibrated readings** | A linear calibration (`a·T + b`) is applied to the raw sensor values |
| 🔊 **On-board audible alarm** | 2 kHz buzzer tone when the disc is above **80 °C** |
| 📱 **Mobile dashboard** | Live gauges and history charts in the Blynk app (iOS/Android) |
| 💰 **Low cost** | Built from common, inexpensive maker parts |

## 🏗 System Architecture

```mermaid
flowchart LR
    A[Brake Disc] -. IR radiation .-> B[MLX90614<br/>IR Sensor]
    B -- I²C --> C[ESP8266<br/>NodeMCU]
    C -- GPIO D5 --> D[🔊 Passive Buzzer]
    C -- WiFi --> E[(Blynk Cloud)]
    E --> F[📱 Blynk Mobile App<br/>Dashboard]
```

## 🛠 Hardware

### Bill of Materials

| # | Component | Qty | Notes |
|---|---|:---:|---|
| 1 | ESP8266 dev board (NodeMCU V3 / Wemos D1 Mini) | 1 | Main controller with WiFi |
| 2 | MLX90614 infrared temperature sensor (GY-906) | 1 | I²C, object range −70 to +380 °C |
| 3 | Passive buzzer | 1 | Driven by `tone()` at 2 kHz |
| 4 | Power supply (e.g. 18650 Li-ion + BMS/boost module) | 1 | 5 V via USB/VIN |
| 5 | Jumper wires / PCB | – | – |

## 🔌 Wiring

<p align="center">
  <img src="docs/images/wiring-diagram.png" alt="Wiring diagram" width="600"/>
</p>

### Pin Mapping

| MLX90614 | NodeMCU |
|---|---|
| VIN | 3V3 |
| GND | GND |
| SCL | D1 (GPIO5) |
| SDA | D2 (GPIO4) |

| Passive Buzzer | NodeMCU |
|---|---|
| + (signal) | **D5 (GPIO14)** |
| − | GND |

> [!IMPORTANT]
> The firmware drives the buzzer from **D5** (`#define BUZZER_PIN D5`). The Fritzing diagram shows the buzzer on 3V, but for the alarm to work it must be wired to **D5**.

## 💻 Software Requirements

| Software | Version / Source |
|---|---|
| [Arduino IDE](https://www.arduino.cc/en/software) | 1.8.x or 2.x |
| ESP8266 board package | `http://arduino.esp8266.com/stable/package_esp8266com_index.json` |
| [Blynk library](https://github.com/blynkkk/blynk-library) | 1.x (Blynk IoT) |
| [Adafruit MLX90614 library](https://github.com/adafruit/Adafruit-MLX90614-Library) | Latest |
| Wire | Included with the ESP8266 core |
| Blynk IoT app | [Android](https://play.google.com/store/apps/details?id=cloud.blynk) / [iOS](https://apps.apple.com/app/blynk-iot/id1559317868) |

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/harrynurisnandar1-oss/brake-thermal-monitor.git
   ```

2. **Install the ESP8266 board package**
   Arduino IDE → *File → Preferences → Additional Boards Manager URLs* → paste the ESP8266 URL from above. Then go to *Tools → Board → Boards Manager* and install **esp8266**.

3. **Install the libraries**
   *Sketch → Include Library → Manage Libraries…* and install:
   - `Blynk` by Volodymyr Shymanskyy
   - `Adafruit MLX90614 Library` by Adafruit

4. **Set up Blynk.** Follow [docs/BLYNK_SETUP.md](docs/BLYNK_SETUP.md) to create the template, the datastreams and the device.

5. **Enter your credentials.** Open `MLX90614_ESP8266_Blynk/MLX90614_ESP8266_Blynk.ino` and fill in:
   ```cpp
   #define BLYNK_TEMPLATE_ID   "YOUR_TEMPLATE_ID"
   #define BLYNK_AUTH_TOKEN    "YOUR_BLYNK_AUTH_TOKEN"
   char ssid[] = "YOUR_WIFI_SSID";
   char pass[] = "YOUR_WIFI_PASSWORD";
   ```

6. **Upload the sketch**
   Select *Tools → Board → NodeMCU 1.0 (ESP-12E Module)*, choose the correct COM port, and click **Upload**.

7. **Check that it works**
   Open the Serial Monitor at **9600 baud** and look for temperature readings. Then open the Blynk app and watch the values update.

## 📱 Blynk Configuration

| Virtual Pin | Data | Type | Unit | Suggested Range |
|:---:|---|---|:---:|:---:|
| **V1** | Ambient temperature (raw) | Double | °C | −40 – 125 |
| **V2** | Object / disc temperature (raw) | Double | °C | 0 – 300 |
| **V3** | Ambient temperature (calibrated) | Double | °C | −40 – 125 |
| **V4** | Object / disc temperature (calibrated) | Double | °C | 0 – 300 |

The full walkthrough is in [docs/BLYNK_SETUP.md](docs/BLYNK_SETUP.md).

## ⚙️ Configuration Reference

| Parameter | Location in code | Default | Description |
|---|---|---|---|
| `THRESHOLD` | `const float THRESHOLD` | `80.0` °C | The buzzer sounds above this disc temperature |
| `a` | `const float a` | `1.02` | Calibration gain |
| `b` | `const float b` | `0.3` | Calibration offset (°C) |
| `BUZZER_PIN` | `#define BUZZER_PIN` | `D5` | Buzzer output pin |
| Sample interval | `delay(10000)` | 10 s | Time between readings |
| Buzzer tone | `tone(BUZZER_PIN, 2000)` | 2 kHz | Alarm frequency |
| Serial baud | `Serial.begin(9600)` | 9600 | Serial Monitor speed |

Calibration formula:

```
T_calibrated = a × T_raw + b  =  1.02 × T_raw + 0.3
```

To work out your own coefficients, see [docs/CALIBRATION.md](docs/CALIBRATION.md).

## 🔍 How It Works

```mermaid
flowchart TD
    S([Power on]) --> I[Initialise Serial, I²C, buzzer pin]
    I --> M{MLX90614 found?}
    M -- No --> H[Print error & halt]
    M -- Yes --> W[Connect to WiFi]
    W --> B[Connect to Blynk Cloud]
    B --> L[Read ambient & object temperature]
    L --> C[Apply calibration a·T + b]
    C --> T{Object temp > 80 °C?}
    T -- Yes --> ON[🔊 Buzzer ON 2 kHz]
    T -- No --> OFF[Buzzer OFF]
    ON --> V{Ambient reading valid?<br/>−40 … 125 °C}
    OFF --> V
    V -- No --> L
    V -- Yes --> P[Print to Serial & send V1–V4 to Blynk]
    P --> D[Wait 10 s] --> L
```

## 🖥 Serial Monitor Output

The firmware's log messages are in Indonesian. A typical startup looks like this:

```
Menghubungkan ke WiFi: YOUR_WIFI_SSID
.....
WiFi Tersambung!
IP Address: 192.168.1.42
Terhubung ke Blynk.
Ambient raw: 29.45 | kalibrasi: 30.34  ||  Object raw: 85.10 | kalibrasi: 87.10
```

| Message | Meaning |
|---|---|
| `Menghubungkan ke WiFi` | Connecting to WiFi |
| `WiFi Tersambung!` | WiFi connected |
| `Terhubung ke Blynk.` | Connected to Blynk |
| `Sensor gagal diinisialisasi. Cek koneksi.` | Sensor failed to initialise; check the wiring |
| `Suhu tidak valid.` | Invalid temperature reading |
| `kalibrasi` | Calibrated |

## 🧰 Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `Sensor gagal diinisialisasi` and the board halts | I²C wiring or power fault | Check SDA→D2 and SCL→D1, and that the sensor has 3.3 V |
| Endless `.....` on the Serial Monitor | Wrong WiFi credentials, or a 5 GHz network | Check the SSID and password. The ESP8266 only supports **2.4 GHz** |
| Device offline in Blynk | Wrong token or template ID | Copy the exact values from Blynk Console → Device Info |
| Buzzer never sounds | Buzzer not wired to D5 | Rewire the buzzer signal pin to **D5** |
| Readings far too low | Sensor too far away or at an angle | Mount it close and perpendicular to the disc. The MLX90614 has a wide field of view |
| Gibberish on the Serial Monitor | Wrong baud rate | Set the Serial Monitor to **9600** |

## 📁 Project Structure

```
brake-thermal-monitor/
├── MLX90614_ESP8266_Blynk/
│   └── MLX90614_ESP8266_Blynk.ino   # Main firmware
├── docs/
│   ├── images/
│   │   └── wiring-diagram.png       # Fritzing wiring diagram
│   ├── BLYNK_SETUP.md               # Blynk template & dashboard guide
│   └── CALIBRATION.md               # Sensor calibration guide
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## 🗺 Roadmap

- [ ] Send Blynk event notifications (push and email) when the threshold is crossed
- [ ] Make the threshold adjustable from the Blynk app
- [ ] Move credentials to a separate `secrets.h` file
- [ ] Non-blocking timing with `BlynkTimer` instead of `delay()`
- [ ] Support several sensors (front and rear discs)
- [ ] Local OLED display for use without a network
- [ ] 3D-printed enclosure and mounting bracket

## 🔐 Security Notice

> [!WARNING]
> Never commit real WiFi passwords or Blynk auth tokens to a public repository. If you have done so, **regenerate the token** in the Blynk Console straight away.

## 🤝 Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before you open a pull request.

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgements

- [Adafruit](https://github.com/adafruit/Adafruit-MLX90614-Library) for the MLX90614 library
- [Blynk](https://blynk.io/) for the IoT platform
- [ESP8266 Arduino Core](https://github.com/esp8266/Arduino) community
- [Fritzing](https://fritzing.org/) for the wiring diagram tool

---

<div align="center">

**Author:** Harry Nur Isnandar · Built as a final thesis project (Tugas Akhir)

⭐ If you find this project useful, please give it a star!

</div>
