# 🪖 IoT Smart Helmet for Civic Workers

**Fall detection and health monitoring on an ESP32, with live data on ThingSpeak.**

![MicroPython](https://img.shields.io/badge/MicroPython-ESP32-2b2728?logo=micropython)
![ThingSpeak](https://img.shields.io/badge/cloud-ThingSpeak-0072bd)
![Sensors](https://img.shields.io/badge/sensors-MPU6050%20%7C%20Pulse%20%7C%20DS18B20-orange)

<img width="466" height="350" alt="image" src="https://github.com/user-attachments/assets/672cf44c-ebeb-4b43-bc9c-8758ac87cbfb" />


## 👥 Meet the Team

<p align="center"><b>Team 9</b> · Introduction to IoT Course Project (24EECF101) · I Semester, 2024–25<br>Department of Electrical & Electronics Engineering</p>

<table align="center">
  <tr>
    <td align="center" width="25%">
      <img src="https://ui-avatars.com/api/?name=Shreksha&background=e8590c&color=fff&size=120&rounded=true&bold=true" width="90"><br>
      <b>Shreksha</b><br>
      <sub>🔌 Hardware & Wiring</sub>
    </td>
    <td align="center" width="25%">
      <img src="https://ui-avatars.com/api/?name=Ayush+Grampurohit&background=1971c2&color=fff&size=120&rounded=true&bold=true" width="90"><br>
      <b>Ayush A N Grampurohit</b><br>
      <sub>💻 Firmware & Sensors</sub>
    </td>
    <td align="center" width="25%">
      <img src="https://ui-avatars.com/api/?name=Disha&background=2f9e44&color=fff&size=120&rounded=true&bold=true" width="90"><br>
      <b>Disha</b><br>
      <sub>☁️ Cloud & Dashboard</sub>
    </td>
    <td align="center" width="25%">
      <img src="https://ui-avatars.com/api/?name=Amogh&background=9c36b5&color=fff&size=120&rounded=true&bold=true" width="90"><br>
      <b>Amogh</b><br>
      <sub>🧪 Testing & Documentation</sub>
    </td>
  </tr>
</table>

| 🧩 What we built | 🛠️ Built with | 💰 Cost | ⏱️ Data to cloud |
|:---:|:---:|:---:|:---:|
| Smart helmet that detects falls and tracks heart rate & temperature | ESP32 · MicroPython · ThingSpeak | ≈ ₹1140 | every 20 s |

1. [Problem statement](#problem-statement)
2. [Features](#features)
3. [How it works](#how-it-works)
4. [Hardware](#hardware)
5. [Wiring](#wiring)
6. [Results](#results)
7. [Setup](#setup)
8. [ThingSpeak dashboard](#thingspeak-dashboard)
9. [Code](#code)
10. [Limitations and future work](#limitations-and-future-work)
11. [Conclusion](#conclusion)

## Problem statement

**Development of an IoT-enabled helmet for fall detection and health monitoring for civic workers.**

Civic workers (sanitation, road, drainage and construction crews) often work alone, in heat, and at heights. A fall, a blow to the head, heat stress or an abnormal heart rate can go unnoticed until it is too late. This helmet monitors the wearer continuously. When something is wrong it sounds a buzzer on the helmet and flags the alert on a cloud dashboard, so a supervisor can respond quickly.

## Features

- **Fall detection**: free fall followed by an impact, sampled 100 times per second
- **Impact detection**: a hard hit on the helmet, for example from a falling object
- **Heart rate** from an analog pulse sensor, updated every beat, with an alert outside 50 to 120 BPM
- **Body temperature** from a DS18B20 probe, with an alert above 37.5 °C
- **Local alarm**: piezo buzzer with different durations for falls, impacts and health warnings
- **Cloud dashboard**: ThingSpeak channel with all readings and an alert code
- **Keeps working offline**: sensing and the buzzer continue when Wi-Fi drops; it reconnects automatically
- All pins and thresholds in one config file; Wi-Fi password and API key kept out of the code

## How it works

### Block diagram

```mermaid
flowchart LR
    A[MPU6050<br>accelerometer] -->|I2C| E((ESP32))
    P[Pulse sensor] -->|ADC| E
    T[DS18B20<br>temperature] -->|1-Wire| E
    E --> B[Buzzer]
    E -->|Wi-Fi| C[(ThingSpeak<br>dashboard)]
    C --> S[Supervisor]
```

### Flowchart

```mermaid
flowchart TD
    S([Power on]) --> W[Connect to Wi-Fi]
    W --> L[Every 10 ms: read accelerometer and pulse sensor]
    L --> F{Free fall then impact,<br>or hard hit?}
    F -- Yes --> FA[Long buzzer alarm<br>flag FALL / IMPACT]
    F -- No --> H
    FA --> H{Body temp > 37.5 °C or<br>heart rate outside 50–120?}
    H -- Yes --> HA[Short buzzer alarm<br>flag health alert]
    H -- No --> U
    HA --> U{20 s since last upload,<br>or 15 s with a fall pending?}
    U -- Yes --> UP[Send all readings + alert code<br>to ThingSpeak]
    U -- No --> L
    UP --> L
```

### Working

1. **Sensor data collection.** The accelerometer, pulse sensor and temperature probe collect real-time data from the worker.
2. **Processing on the ESP32.** The ESP32 checks every reading against safe limits.
3. **Fall detection.** When a person falls, the head is briefly in free fall (total acceleration drops well below 1 g) and then hits the ground (a spike well above 1 g). The firmware looks for that pattern: a reading below 0.4 g followed within 1 s by one above 2.5 g. Walking, nodding and bending don't produce it. A spike above 4 g with no free fall first is reported as an impact.
4. **Heart rate.** The pulse sensor shines light into the skin and measures how much comes back; it changes slightly with each heartbeat. The firmware counts each rising edge through a threshold, ignores edges closer than 300 ms (above 200 BPM), and averages the last 8 beat intervals.
5. **Body temperature.** The DS18B20 is read every 2 s without pausing the rest of the program.
6. **Local alert.** The buzzer beeps for 10 s on a fall, 5 s on an impact and 1 s on a health warning.
7. **Remote alert.** Every 20 s all readings and an alert code are sent to ThingSpeak in one request. A fall or impact is sent sooner, as soon as ThingSpeak's 15 s limit allows.

## Hardware

### Components

| Component | Part | Role |
|---|---|---|
| Microcontroller | ESP32 DevKit | Reads the sensors, decides on alerts, sends data over Wi-Fi |
| Accelerometer | MPU6050 (GY-521) | 3-axis acceleration (plus gyroscope) over I2C, used for fall and impact detection |
| Heart-rate sensor | Analog pulse sensor | Light reflected from the skin changes with each heartbeat |
| Body temperature | DS18B20 waterproof probe | Digital temperature sensor on a 1-Wire bus |
| Buzzer | Piezo buzzer | Audible alarm for the worker and people nearby |

### Bill of materials

| Component | Part | Qty | Cost (INR) |
|---|---|---|---|
| Microcontroller | ESP32 DevKit | 1 | 450 |
| Accelerometer | MPU6050 (GY-521) | 1 | 200 |
| Heart-rate sensor | Analog pulse sensor | 1 | 290 |
| Body temperature | DS18B20 waterproof probe | 1 | 150 |
| Buzzer | Piezo buzzer | 1 | 30 |
| Resistor | 4.7 kΩ (DS18B20 pull-up) | 1 | – |
| Jumper wires | Male-to-male, male-to-female | 15 | 20 |
| Breadboard | | 1 | – |
| **Total** | | | **≈ 1140** |

## Wiring

All modules run from the ESP32's **3.3 V** pin and share a common **GND**.

| Module | Module pin | ESP32 pin | Notes |
|---|---|---|---|
| MPU6050 | VCC / GND | 3V3 / GND | |
| | SDA | GPIO 21 | I2C data |
| | SCL | GPIO 22 | I2C clock |
| Pulse sensor | + / − | 3V3 / GND | |
| | S (signal) | GPIO 32 | ADC1 pin, so it still works while Wi-Fi is on |
| DS18B20 | VDD / GND | 3V3 / GND | |
| | DQ (data) | GPIO 4 | add a **4.7 kΩ resistor between DQ and 3V3** |
| Piezo buzzer | + / − | GPIO 23 / GND | |

```
            ESP32 DevKit
          ┌───────────────┐
  3V3 ────┤3V3      GPIO23├──── Buzzer (+)
  GND ────┤GND      GPIO22├──── MPU6050 SCL
          │         GPIO21├──── MPU6050 SDA
          │         GPIO32├──── Pulse sensor S
          │         GPIO4 ├──┬─ DS18B20 DQ
          └───────────────┘  └─ 4.7k ── 3V3
```

**On a real helmet:** the pulse sensor and DS18B20 go against the forehead under the inner headband; the MPU6050 is fixed firmly to the helmet shell so it moves with the head.

## Results

### Prototype

The complete circuit (ESP32, MPU6050, pulse sensor, DS18B20 and buzzer) was built on a breadboard, as shown in the photo at the top. The ESP32 read all three sensors, printed the readings on the serial monitor, sent them over Wi-Fi to a ThingSpeak channel, and sounded the buzzer when a reading crossed its threshold.

<!-- Add your own screenshots here, for example:
![Serial monitor output](docs/images/serial-output.png)
![ThingSpeak dashboard](docs/images/dashboard.png) -->

### Expected impact

- **Improved safety:** falls and abnormal heart rate or temperature are detected as they happen.
- **Faster response:** supervisors see alerts on the dashboard instead of waiting for someone to report them.
- **Fewer serious injuries:** early warning of heat stress or fatigue allows intervention before a collapse.
- **Data insights:** logged readings show trends that can guide safer work schedules.

### Improvements over the first version

| Problem in the first version | Fix |
|---|---|
| Four separate ThingSpeak requests sent together; ThingSpeak accepts one per 15 s, so three were rejected | All readings sent in one request |
| Accelerometer read only once every ~25 s, so falls were missed | Read every 10 ms |
| MPU6050 left at ±2 g, so impacts were clipped | Set to ±8 g |
| Fall check was only "acceleration > 2 g" | Free fall followed by impact; very hard hit reported as impact |
| Program crashed if the temperature sensor gave no reading | Missing readings handled |
| Heart rate measured but never checked | Alert outside 50 to 120 BPM |
| Wi-Fi password and API key written in the code | Moved to a separate `config.py` |

## Setup

### 1. Flash MicroPython onto the ESP32

Download the ESP32 firmware from [micropython.org/download/ESP32_GENERIC](https://micropython.org/download/ESP32_GENERIC/) and flash it from **Thonny** (*Tools → Options → Interpreter → Install or update MicroPython*).

### 2. Configure

Copy `config.example.py` (in the Code section below) to a file named `config.py` and fill in your Wi-Fi name, password and ThingSpeak write key.

### 3. Upload the code

In **Thonny**, open each of the five files (`main.py`, `config.py`, `mpu6050.py`, `fall_detector.py`, `pulse.py`) and use *File → Save as → MicroPython device*. `main.py` runs automatically every time the ESP32 powers on.

### 4. Calibrate the pulse sensor

The pulse sensor's resting level differs between sensors. With the sensor on your fingertip, run this in Thonny and open *View → Plotter*:

```python
from machine import ADC, Pin
import time
adc = ADC(Pin(32)); adc.atten(ADC.ATTN_11DB)
while True:
    print(adc.read()); time.sleep_ms(20)
```

Set `PULSE_ADC_THRESHOLD` in `config.py` about one third of the way from the flat baseline up to the peaks.

### 5. Test fall detection safely

Drop the helmet (electronics secured) onto a mattress from about 1 m; it should report `FALL`. Then wear it and walk, climb stairs and bend for a few minutes; nothing should be reported. Never test by having a person actually fall.

## ThingSpeak dashboard

Create a channel at [thingspeak.mathworks.com](https://thingspeak.mathworks.com) with five fields and copy its **Write API Key** into `config.py`.

| Field | Reading |
|---|---|
| 1 | Body temperature (°C) |
| 2 | Heart rate (BPM) |
| 3 | Peak acceleration since last upload (g) |
| 4 | MPU6050 chip temperature (°C) |
| 5 | Alert code |

**Alert code (field 5)** adds up these flags: `0` normal · `1` high temperature · `2` abnormal heart rate · `4` fall · `8` impact. For example, `5` = fall + high temperature.

## Code

MicroPython for the ESP32. Click a file name to expand it.


<details>
<summary><b>main.py</b></summary>

```python
"""IoT smart helmet for civic workers - ESP32 + MicroPython.

Reads an MPU6050 (fall / impact), an analog pulse sensor (heart rate) and a
DS18B20 (body temperature), sounds a buzzer on danger, and uploads readings
to ThingSpeak.

The main loop never blocks for long: sensors are sampled every 10 ms so a
fall (which lasts well under a second) is not missed while waiting on
temperature conversions or uploads.
"""

import time
import network
import onewire
import ds18x20
from machine import ADC, Pin, SoftI2C

try:
    import urequests as requests
except ImportError:  # newer MicroPython builds
    import requests

import config
from fall_detector import FALL, IMPACT, FallDetector
from mpu6050 import MPU6050
from pulse import PulseCounter

SAMPLE_MS = 10            # 100 Hz sensor sampling
TEMP_PERIOD_MS = 2000     # body temperature every 2 s
TEMP_CONVERSION_MS = 750  # DS18B20 12-bit conversion time
WIFI_RETRY_MS = 30000
THINGSPEAK_MIN_GAP_MS = 15000
THINGSPEAK_URL = "http://api.thingspeak.com/update"

# Alert flags, combined into one number and uploaded as field5
ALERT_HIGH_TEMP = 1
ALERT_HEART_RATE = 2
ALERT_FALL = 4
ALERT_IMPACT = 8


class Buzzer:
    """Non-blocking beeper: beeps at 4 Hz until the alarm time runs out."""

    def __init__(self, pin):
        self.pin = pin
        self.pin.off()
        self._until = None

    def alarm(self, duration_ms):
        until = time.ticks_add(time.ticks_ms(), duration_ms)
        if self._until is None or time.ticks_diff(until, self._until) > 0:
            self._until = until

    def update(self, now):
        if self._until is None:
            return
        if time.ticks_diff(self._until, now) <= 0:
            self._until = None
            self.pin.off()
        else:
            self.pin.value((now // 125) % 2)


def wifi_connect(wlan, wait_ms=15000):
    if wlan.isconnected():
        return True
    print("Connecting to Wi-Fi", config.WIFI_SSID)
    wlan.connect(config.WIFI_SSID, config.WIFI_PASSWORD)
    start = time.ticks_ms()
    while not wlan.isconnected():
        if time.ticks_diff(time.ticks_ms(), start) > wait_ms:
            print("Wi-Fi not available, will retry later")
            return False
        time.sleep_ms(200)
    print("Connected, IP:", wlan.ifconfig()[0])
    return True


def upload(fields):
    """Send all fields in ONE request (ThingSpeak rejects updates <15 s apart)."""
    query = "&".join("field%d=%s" % (n, v) for n, v in fields.items() if v is not None)
    url = "%s?api_key=%s&%s" % (THINGSPEAK_URL, config.THINGSPEAK_WRITE_KEY, query)
    try:
        r = requests.get(url)
        entry_id = r.text.strip()
        r.close()
    except Exception as e:
        print("Upload error:", e)
        return False
    if entry_id == "0":  # ThingSpeak answers "0" when it rejects an update
        print("ThingSpeak rejected the update (rate limit or wrong key)")
        return False
    print("Uploaded entry", entry_id, fields)
    return True


def main():
    buzzer = Buzzer(Pin(config.PIN_BUZZER, Pin.OUT))

    i2c = SoftI2C(sda=Pin(config.PIN_I2C_SDA), scl=Pin(config.PIN_I2C_SCL), freq=400000)
    mpu = MPU6050(i2c, accel_range_g=8)

    adc = ADC(Pin(config.PIN_PULSE))
    adc.atten(ADC.ATTN_11DB)  # full 0-3.3 V input range

    ds = ds18x20.DS18X20(onewire.OneWire(Pin(config.PIN_DS18B20)))
    roms = ds.scan()
    print("DS18B20 found:", roms if roms else "none - check wiring and pull-up")

    falls = FallDetector(config.FREE_FALL_G, config.IMPACT_G, config.IMPACT_ONLY_G,
                         config.FALL_WINDOW_MS, ticks_diff=time.ticks_diff)
    pulse = PulseCounter(config.PULSE_ADC_THRESHOLD, config.PULSE_HYSTERESIS,
                         ticks_diff=time.ticks_diff)

    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wifi_connect(wlan)

    now = time.ticks_ms()
    last_wifi_try = now
    last_temp = now
    temp_started = None
    last_upload = time.ticks_add(now, -THINGSPEAK_MIN_GAP_MS)
    body_temp = None
    peak_g = 0.0
    alerts = 0  # alert flags since the last successful upload

    print("Monitoring started")
    while True:
        now = time.ticks_ms()

        # --- Fall / impact (every sample) ---
        g = mpu.read_accel_magnitude()
        if g > peak_g:
            peak_g = g
        event = falls.update(g, now)
        if event == FALL:
            print("FALL detected (%.2f g)" % g)
            alerts |= ALERT_FALL
            buzzer.alarm(10000)
        elif event == IMPACT:
            print("Hard IMPACT on helmet (%.2f g)" % g)
            alerts |= ALERT_IMPACT
            buzzer.alarm(5000)

        # --- Heart rate (every sample) ---
        pulse.update(adc.read(), now)

        # --- Body temperature (non-blocking DS18B20 read) ---
        if roms and temp_started is None and time.ticks_diff(now, last_temp) >= TEMP_PERIOD_MS:
            ds.convert_temp()
            temp_started = now
        elif temp_started is not None and time.ticks_diff(now, temp_started) >= TEMP_CONVERSION_MS:
            try:
                body_temp = ds.read_temp(roms[0])
            except Exception as e:
                print("DS18B20 read error:", e)
            temp_started = None
            last_temp = now
            if body_temp is not None and body_temp > config.BODY_TEMP_HIGH_C:
                if not alerts & ALERT_HIGH_TEMP:
                    print("High body temperature: %.2f C" % body_temp)
                alerts |= ALERT_HIGH_TEMP
                buzzer.alarm(1000)

        bpm = pulse.bpm(now)
        if bpm is not None and not (config.BPM_LOW <= bpm <= config.BPM_HIGH):
            if not alerts & ALERT_HEART_RATE:
                print("Abnormal heart rate: %d BPM" % bpm)
                buzzer.alarm(1000)
            alerts |= ALERT_HEART_RATE

        buzzer.update(now)

        # --- Wi-Fi reconnect ---
        if not wlan.isconnected() and time.ticks_diff(now, last_wifi_try) > WIFI_RETRY_MS:
            last_wifi_try = now
            wifi_connect(wlan, wait_ms=5000)

        # --- Upload (sooner if there is a fall/impact to report) ---
        since_upload = time.ticks_diff(now, last_upload)
        urgent = alerts & (ALERT_FALL | ALERT_IMPACT)
        due = since_upload >= config.UPLOAD_INTERVAL_MS or (urgent and since_upload >= THINGSPEAK_MIN_GAP_MS)
        if due and wlan.isconnected():
            fields = {
                1: None if body_temp is None else "%.2f" % body_temp,
                2: bpm,
                3: "%.2f" % peak_g,
                4: "%.2f" % mpu.read_temperature(),
                5: alerts,
            }
            print("Temp:", fields[1], "C | BPM:", bpm, "| Peak:", fields[3], "g | Alerts:", alerts)
            if upload(fields):
                alerts = 0
                peak_g = 0.0
            last_upload = time.ticks_ms()  # also back off after a failed try

        time.sleep_ms(SAMPLE_MS)


try:
    main()
except KeyboardInterrupt:
    print("Stopped")
finally:
    Pin(config.PIN_BUZZER, Pin.OUT).off()
```

</details>

<details>
<summary><b>config.example.py</b></summary>

```python
# Copy this file to config.py and fill in your own values.
# config.py is listed in .gitignore, so your Wi-Fi password and API key
# never get pushed to GitHub.

# --- Network ---
WIFI_SSID = "your-wifi-name"
WIFI_PASSWORD = "your-wifi-password"

# --- ThingSpeak ---
# Channel -> API Keys -> "Write API Key"
THINGSPEAK_WRITE_KEY = "YOUR_WRITE_API_KEY"
# Free ThingSpeak accounts accept one update every 15 s, so stay above that.
UPLOAD_INTERVAL_MS = 20000

# --- Pins (ESP32 DevKit) ---
PIN_DS18B20 = 4      # DS18B20 data (needs a 4.7k pull-up to 3.3 V)
PIN_PULSE = 32       # analog pulse sensor signal (ADC1 pin, works with Wi-Fi on)
PIN_I2C_SDA = 21     # MPU6050 SDA
PIN_I2C_SCL = 22     # MPU6050 SCL
PIN_BUZZER = 23      # piezo buzzer (+)

# --- Health thresholds ---
BODY_TEMP_HIGH_C = 37.5
BPM_LOW = 50
BPM_HIGH = 120

# Raw ADC level (0-4095) that counts as a heartbeat peak.
# Calibrate it for your sensor: see docs/calibration.md
PULSE_ADC_THRESHOLD = 2200
PULSE_HYSTERESIS = 100

# --- Fall / impact detection (units of g) ---
FREE_FALL_G = 0.4        # below this the helmet is in free fall
IMPACT_G = 2.5           # impact that confirms a fall after free fall
IMPACT_ONLY_G = 4.0      # hard hit on the helmet with no free fall first
FALL_WINDOW_MS = 1000    # free fall must be followed by impact within this time
```

</details>

<details>
<summary><b>mpu6050.py</b></summary>

```python
"""Minimal MPU6050 driver for MicroPython (accelerometer + die temperature)."""

from time import sleep_ms
from math import sqrt

_ADDRESS = 0x68
_PWR_MGMT_1 = 0x6B
_ACCEL_CONFIG = 0x1C
_ACCEL_XOUT_H = 0x3B
_TEMP_OUT_H = 0x41

# Full-scale range -> (ACCEL_CONFIG value, LSB per g)
_RANGES = {
    2: (0x00, 16384.0),
    4: (0x08, 8192.0),
    8: (0x10, 4096.0),
    16: (0x18, 2048.0),
}


class MPU6050:
    def __init__(self, i2c, address=_ADDRESS, accel_range_g=8):
        """accel_range_g: 2, 4, 8 or 16.

        The chip powers up at +/-2 g, which saturates during a real impact,
        so the default here is +/-8 g.
        """
        self.i2c = i2c
        self.address = address
        config_value, self._lsb_per_g = _RANGES[accel_range_g]
        self.i2c.writeto_mem(self.address, _PWR_MGMT_1, b"\x00")  # wake up
        sleep_ms(100)
        self.i2c.writeto_mem(self.address, _ACCEL_CONFIG, bytes([config_value]))

    def _read_words(self, register, count):
        data = self.i2c.readfrom_mem(self.address, register, 2 * count)
        values = []
        for i in range(count):
            value = (data[2 * i] << 8) | data[2 * i + 1]
            values.append(value - 65536 if value > 32767 else value)
        return values

    def read_accel(self):
        """Acceleration on each axis in g, as a tuple (x, y, z)."""
        x, y, z = self._read_words(_ACCEL_XOUT_H, 3)
        s = self._lsb_per_g
        return x / s, y / s, z / s

    def read_accel_magnitude(self):
        """Total acceleration in g (about 1.0 when the helmet is still)."""
        x, y, z = self.read_accel()
        return sqrt(x * x + y * y + z * z)

    def read_temperature(self):
        """Chip die temperature in deg C (not body or air temperature)."""
        return self._read_words(_TEMP_OUT_H, 1)[0] / 340.0 + 36.53
```

</details>

<details>
<summary><b>fall_detector.py</b></summary>

```python
"""Fall and impact detection from accelerometer magnitude.

Pure Python with no hardware imports, so it runs on the ESP32 and can also
be unit-tested on a PC (see tests/).

A fall shows up as a short free fall (total acceleration well below 1 g)
followed by an impact (well above 1 g). A hard hit on the helmet with no
free fall before it (for example a falling object) is reported separately.
"""

FALL = "FALL"
IMPACT = "IMPACT"


def _plain_diff(a, b):
    return a - b


class FallDetector:
    def __init__(self, free_fall_g=0.4, impact_g=2.5, impact_only_g=4.0,
                 window_ms=1000, ticks_diff=None):
        self.free_fall_g = free_fall_g
        self.impact_g = impact_g
        self.impact_only_g = impact_only_g
        self.window_ms = window_ms
        # On the ESP32 pass time.ticks_diff so the timer wrap-around is handled.
        self._diff = ticks_diff or _plain_diff
        self._free_fall_at = None

    def update(self, accel_g, now_ms):
        """Feed one acceleration-magnitude sample (in g).

        Returns FALL, IMPACT or None.
        """
        if accel_g < self.free_fall_g:
            self._free_fall_at = now_ms
            return None

        if self._free_fall_at is not None:
            if self._diff(now_ms, self._free_fall_at) > self.window_ms:
                self._free_fall_at = None
            elif accel_g > self.impact_g:
                self._free_fall_at = None
                return FALL

        if accel_g > self.impact_only_g:
            return IMPACT
        return None
```

</details>

<details>
<summary><b>pulse.py</b></summary>

```python
"""Heart-rate (BPM) from an analog pulse sensor.

Pure Python with no hardware imports, so it can be unit-tested on a PC.

A beat is counted on each rising edge of the signal through the threshold.
BPM is the average of the last few beat-to-beat intervals, so it updates
every beat instead of once per 10-second window.
"""


def _plain_diff(a, b):
    return a - b


class PulseCounter:
    def __init__(self, threshold, hysteresis=100, refractory_ms=300,
                 max_gap_ms=2000, max_intervals=8, ticks_diff=None):
        self.threshold = threshold
        self.hysteresis = hysteresis
        self.refractory_ms = refractory_ms   # 300 ms -> max 200 BPM
        self.max_gap_ms = max_gap_ms         # 2000 ms -> min 30 BPM
        self.max_intervals = max_intervals
        self._diff = ticks_diff or _plain_diff
        self._above = False
        self._last_beat = None
        self._intervals = []

    def update(self, raw, now_ms):
        """Feed one raw ADC sample. Returns True when a beat is detected."""
        if raw > self.threshold:
            if self._above:
                return False
            self._above = True
            if self._last_beat is None:
                self._last_beat = now_ms
                return True
            gap = self._diff(now_ms, self._last_beat)
            if gap < self.refractory_ms:
                return False  # noise or the dicrotic notch, not a new beat
            if gap <= self.max_gap_ms:
                self._intervals.append(gap)
                if len(self._intervals) > self.max_intervals:
                    self._intervals.pop(0)
            else:
                self._intervals = []  # signal was lost; start again
            self._last_beat = now_ms
            return True

        if raw < self.threshold - self.hysteresis:
            self._above = False
        return False

    def bpm(self, now_ms):
        """Current BPM, or None if there is no recent, steady signal."""
        if self._last_beat is None or len(self._intervals) < 3:
            return None
        if self._diff(now_ms, self._last_beat) > self.max_gap_ms:
            return None
        return round(60000 * len(self._intervals) / sum(self._intervals))
```

</details>


## Limitations and future work

**Limitations**

- Tested as a breadboard prototype, not yet mounted in a helmet or tested in the field.
- The thresholds are starting values and need tuning with real wear data.
- The DS18B20 measures skin temperature, which runs a few degrees below core temperature.
- Uploads briefly pause sampling (around 1 s), so a fall exactly during an upload could be missed.
- **This is a student project, not a certified safety or medical device.**

**Future work**

- [ ] Mount the electronics in a helmet with a Li-ion battery and charging module
- [ ] Add a GPS module (NEO-6M) so supervisors see where an alert happened
- [ ] SOS push button, and a cancel button for false alarms
- [ ] Instant alerts to a phone (Telegram bot or SMS via GSM module)
- [ ] Replace the analog pulse sensor with a MAX30102 (heart rate + SpO₂)
- [ ] Gas sensor (MQ series) for sewer and drainage work

## Conclusion

The IoT-enabled helmet combines fall and impact detection with continuous heart-rate and body-temperature monitoring in a low-cost (about ₹1140) ESP32 system. It warns the worker with a buzzer and lets supervisors follow every worker's condition remotely on a live dashboard, so help can reach a worker faster after a fall or during heat stress. With field testing, a battery and GPS, it can become a practical safety tool for civic workers in hazardous environments.