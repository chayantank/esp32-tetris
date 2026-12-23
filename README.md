# Tetris on the ESP32

A falling-block game for the ESP32, played with a joystick on a 128×64 OLED screen turned upright.

## Features

- Upright screen, 64 pixels wide and 128 high, with a field of 10 by 20 blocks
- Outline that shows where the piece will land, and a preview of the next piece
- Music (Korobeiniki) and sound effects that don't stop the game
- Animated title, line clears and game over screen
- High score kept when the power is off

## Components Required

| Component | Quantity | Notes |
|---|---|---|
| ESP32 DevKit V1 (30-pin) | 1 | Any ESP32 with ADC pins on GPIO 34/35 works |
| SSD1306 OLED Display (128×64, I2C) | 1 | I2C address must be `0x3C` |
| Analog Joystick Module (KY-023) | 1 | Has VRx, VRy analog outputs + SW (click) button |
| Passive Buzzer | 1 | An active buzzer can't play melodies |
| Breadboard | 1 | For prototyping connections |
| Jumper Wires (M-M, M-F) | ~12 | For wiring everything together |

## Pin Mapping & Wiring

### OLED Display (I2C, SSD1306 128×64)

| OLED Pin | ESP32 Pin | Notes |
|---|---|---|
| **VCC** | **3.3V** | Power supply (do NOT use 5V unless module has a regulator) |
| **GND** | **GND** | Ground |
| **SDA** | **GPIO 21** | I2C Data (ESP32 default SDA) |
| **SCL** | **GPIO 22** | I2C Clock (ESP32 default SCL) |

### Joystick (analog, KY-023 or similar)

| Joystick Pin | ESP32 Pin | GPIO | Notes |
|---|---|---|---|
| **VRx** (X-axis) | **GPIO 34** | ADC1_CH6 | Analog input for Left/Right |
| **VRy** (Y-axis) | **GPIO 35** | ADC1_CH7 | Analog input for Rotate and Soft Drop |
| **SW** (Click) | **GPIO 27** | Digital | Hard Drop button (uses internal pull-up) |
| **+5V / VCC** | **3.3V** | | Power (3.3V on ESP32) |
| **GND** | **GND** | | Ground |

> **Joystick thresholds:** The code reads analog values (0–4095 range on ESP32). Movement is triggered below `1200` or above `2800`.

### Passive Buzzer

| Buzzer Pin | ESP32 Pin | Notes |
|---|---|---|
| **Signal (+)** | **GPIO 14** | PWM output for playing music |
| **GND (-)** | **GND** | Ground |

### Wiring Diagram (Text)

```
ESP32 DevKit V1
┌──────────────────────┐
│                      │
│  3.3V ──────┬────── OLED VCC
│             ├────── Joystick VCC
│             │
│  GND ───────┼────── OLED GND
│             ├────── Joystick GND
│             └────── Buzzer GND
│                      │
│  GPIO 21 (SDA) ───── OLED SDA
│  GPIO 22 (SCL) ───── OLED SCL
│                      │
│  GPIO 34 ──────────── Joystick VRx (X-axis → Left/Right)
│  GPIO 35 ──────────── Joystick VRy (Y-axis → Rotate / Soft Drop)
│  GPIO 27 ──────────── Joystick SW  (Click → Hard Drop)
│                      │
│  GPIO 14 ──────────── Buzzer Signal (+)
│                      │
└──────────────────────┘
```

### All pins in use

| GPIO | Function | Direction | Type |
|---|---|---|---|
| 21 | I2C SDA (OLED) | Bidirectional | I2C |
| 22 | I2C SCL (OLED) | Output | I2C |
| 34 | Joystick X-axis | Input | Analog (ADC) |
| 35 | Joystick Y-axis | Input | Analog (ADC) |
| 27 | Joystick SW | Input | Digital (Pull-up) |
| 14 | Buzzer Signal | Output | PWM (LEDC) |

## Software Setup (PlatformIO)

This project is built using **PlatformIO**, rather than the standard Arduino IDE, to better organize the source files.

1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Install the **PlatformIO IDE** extension in VSCode.
3. Clone or download this repository.
4. Open the `tetris` folder in VSCode. PlatformIO will automatically detect the `platformio.ini` file and download the required ESP32 toolchains and libraries (Adafruit GFX and Adafruit SSD1306).
5. Connect your ESP32 via USB.
6. Click the **Upload** button (the right-pointing arrow at the bottom of the VSCode window) to compile and flash to the board.

## Controls

| Input | Action |
|---|---|
| Joystick Left (X-axis < 1200) | Move Piece Left |
| Joystick Right (X-axis > 2800) | Move Piece Right |
| Joystick Down (Y-axis > 2800) | Soft Drop (Accelerate fall) |
| Joystick Up (Y-axis < 1200) | Rotate Clockwise / Start Game |
| Joystick Click (GPIO 27) | Hard Drop / Start Game |

> **Note:** Hold left or right to slide a piece to the edge of the board.

## Scoring

1, 2, 3 or 4 lines at once give 100, 300, 500 or 800 points, a soft drop 1 point per cell and a hard drop 2 per row. The level goes up every 10 lines, and pieces fall faster with each level.

## Project Structure

```
tetris/
├── platformio.ini    # PlatformIO configuration and library dependencies
├── src/
│   ├── main.cpp      # Main game loop, scene management, rendering orchestrator
│   ├── config.h      # All pin definitions, game tuning constants, display settings
│   ├── display.h/cpp # OLED rendering engine, animations, layout drawing
│   ├── input.h/cpp   # Joystick analog reads & debouncing logic
│   ├── game.h/cpp    # Tetris mechanics, piece logic, line clearing, scoring
│   └── sound.h/cpp   # PWM audio engine, background music playback, SFX interrupts
├── LICENSE           # MIT
└── README.md         # This file
```

## Credits & License

- **Tetris** is a registered trademark of The Tetris Company.
- Game code by **Chayan Tank**.
- Built using Adafruit GFX and Adafruit SSD1306 libraries.

The code is under the MIT License, see [LICENSE](LICENSE). The licence covers the code, not the name Tetris. This project is not affiliated with The Tetris Company.
