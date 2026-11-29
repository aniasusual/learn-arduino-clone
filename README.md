# Learn Arduino

> Learn Arduino on an interactive 3D board: wire LEDs, buttons, sensors, motors and servos, then run the code and watch it work. 16 free beginner lessons.

**Live App:** [https://learn-arduino-red.vercel.app](https://learn-arduino-red.vercel.app)

## Overview

**Learn Arduino** is a browser-based, interactive 3D electronics and microcontroller course built around the Arduino Uno (ATmega328P). Learners explore 3D breadboard circuits, tweak component parameters in real time, inspect 2D circuit schematics and pinouts, and run Arduino C++ sketches with live line tracing and a built-in Serial Monitor.

## Key Features

- **Interactive 3D Stage & Minimap**: Pan (`WASD` or drag), rotate (`Q` / `E`), zoom (scroll), reset view (`R`), and navigate the circuit board via an interactive 2D minimap.
- **Live Current Flow & 2D Schematic**: Toggle real-time wire current-flow animation (`F`) and an interactive 2D circuit schematic overlay (`C`) that reflects live pin states (`HIGH`, `LOW`, `PWM %`, and analog readings).
- **16 Guided Beginner Lessons**:
  1. **Meet the board** — Arduino Uno hardware tour (USB, ATmega328P, power jack, digital/PWM & analog headers)
  2. **Blink an LED** — Digital output (`digitalWrite`), delay timing, and series resistor values (`220 Ω`, `1 kΩ`, `10 kΩ`)
  3. **Push a button** — Digital input (`digitalRead`), `10 kΩ` pull-down resistor, and hold vs. toggle debounce logic
  4. **Turn a knob** — Potentiometer voltage divider (`analogRead` on `A0`) and PWM LED dimming (`analogWrite` on `~D9`)
  5. **Mix colours** — Common-cathode RGB LED color mixing across PWM pins `~9`, `~10`, and `~11`
  6. **Sense light** — GL5528 LDR photoresistor divider with an interactive 3D desk lamp and night-light threshold
  7. **Read a sensor** — HC-SR04 ultrasonic distance sensor (`pulseIn`) with movable 3D obstacles
  8. **Make a sound** — Passive piezo buzzer playing melodies (`Scale`, `Twinkle`, `Ode to Joy`) with `tone()`
  9. **Mini piano** — 8-key synthesizer on `D2–D9` using `INPUT_PULLUP` and selectable octaves/notation
  10. **Control a motor** — DC motor speed ramping through a TIP120 Darlington transistor on `~D6`
  11. **Sense heat** — TMP36 temperature sensor on `A0` with an interactive hairdryer and cooling fan thermostat
  12. **Sweep a servo** — SG90 micro servo position control (`0–180°`) using `<Servo.h>`
  13. **Spin the wheel** — 28BYJ-48 stepper motor and ULN2003 driver prize wheel using `<AccelStepper.h>`
  14. **Smart plant** — Capacitive soil moisture sensor and 128×64 I²C OLED screen (`<Adafruit_SSD1306.h>`) with interactive watering can
  15. **Feel the force** — FSR 402 force-sensing resistor strength tester with weights (`50 g`–`500 g`), servo needle, and bell
  16. **Build a project** — Ultrasonic parking sensor with a 3-LED traffic light module (`D2–D4`)
- **"Try it yourself" Sketch Runner & Serial Monitor**: Interactive code card with clickable inline parameters, one-click sketch copy, simulated upload/run (`Space`), active line tracing, and a resizable Serial Monitor console.
- **4-Tab Lesson Reference & Part Inspector**: Switch between **Overview**, **Pinout**, **Example**, and **Specifications**, or click any 3D component to inspect and adjust its properties.
- **12 Languages Supported**: English (`en`), Español (`es`), Português (`pt`), Français (`fr`), Deutsch (`de`), Italiano (`it`), Türkçe (`tr`), Bahasa Indonesia (`id`), 简体中文 (`zh`), 日本語 (`ja`), 한국어 (`ko`), and हिन्दी (`hi`).

## Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES Modules, WebGL / 3D Canvas Stage), Vite
- **Backend (Starter API)**: Express (`server/index.js`) with `/api/health`, `/api/items`, and `/api/items/:id`
- **Deployment**: Vercel (`vercel.json`)

## Getting Started

### Prerequisites

- [Bun](https://bun.sh/) or Node.js (v18+)

### Installation & Local Development

```bash
# Install dependencies
bun install

# Start both the Vite frontend (port 3000) and Express API server (port 5001)
bun run dev

# Or run the frontend dev server alone
bun run dev:frontend
```

### Production Build

```bash
bun run build
bun run preview
```
