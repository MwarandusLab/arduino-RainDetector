# Rain Detector (Arduino + GSM)

An Arduino sketch that detects rain with a rain sensor and sends an **SMS alert** ("ALERT: RAIN DETECTED") over a SIM800L GSM module.

---

## What it does

Reads a digital rain sensor; on rain it sends an alert SMS via SIM800L in text mode.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Sensor | Rain sensor (digital) |
| GSM | SIM800L (`SoftwareSerial` 9/10), SMS text mode |

## Project structure

```
RainDetector.ino   Rain sensor → SMS alert via SIM800L
```

## Getting started

1. Open in Arduino IDE; wire the rain sensor and SIM800L.
2. Set your destination phone number before uploading.

## Notes

- Destination number is set in code (demo) — change it before deploying.

---

© MwarandusLab. All rights reserved.
