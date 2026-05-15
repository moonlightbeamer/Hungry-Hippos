# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

An Arduino-based two-player ball detection and scoring game. Players insert colored balls into a spinning wheel; RGB sensors classify each ball's color, stepper motors advance the wheel, and scores are displayed on 7-segment displays and Grove LCD screens. The primary controller is an Arduino Mega.

## Build & Upload Commands

There is no CMake, Makefile, or PlatformIO config. All builds go through the Arduino IDE GUI or `arduino-cli`.

```bash
# Compile the main sketch
arduino-cli compile --fqbn arduino:avr:mega Detection-Display/main

# Upload to board (find port with: arduino-cli board list)
arduino-cli upload -p /dev/cu.usbmodem* --fqbn arduino:avr:mega Detection-Display/main

# Open serial monitor at 9600 baud
arduino-cli monitor -p /dev/cu.usbmodem* --config baudrate=9600
```

There are no automated tests. All verification is manual: hard-code a value in `setup()`, upload, and observe Serial output or the physical display.

## Production Sketch: `Detection-Display/main/`

This is the active sketch. `Detection-Display/main_FSM/` is an alternative FSM-based version. Everything else in `Detection-Display/` is experimental or archived.

### Module Responsibilities

| File | Responsibility |
|---|---|
| `main.ino` | `setup()` / `loop()`, all global variables, calibration data arrays |
| `sensor.cpp/h` | RGB sensing, LED control, voting-based ball classification (`classify`) |
| `spin.cpp/h` | Stepper motor control, AS5600 magnetic encoder reads, `spinBackToZero` |
| `countdown.cpp/h` | Game timer using `millis()` |
| `lcd.cpp/h` | Grove RGB LCD screens (start, game, win/loss/tie messages) |
| `points.cpp/h` | `display_points` — writes score to the 7-segment display |
| `mux.cpp/h` | TCA9548A I2C mux channel selection via `TCAsel()` |

## Critical Architecture: I2C Multiplexer Pattern

All I2C devices (sensors, encoders, LCD screens) share the same bus via a **TCA9548A multiplexer at address `0x70`**. Player 1 is on channel 2; player 2 is on channel 7.

**Always call `TCAsel(player)` before accessing any I2C device.** Forgetting this is the most common source of reads crossing between players.

```cpp
TCAsel(player1);  // channel 2
RGB_sensor1.readRed();

TCAsel(player2);  // channel 7
RGB_sensor2.readRed();
```

## Ball Classification Pipeline

`classify()` in `sensor.cpp` runs a voting window (~500 ms, sampled every 5 ms) and picks the color whose calibrated RGB average is nearest to the sampled readings (Euclidean distance in RGB space). The result indexes into `colorNames[]` and `pointsPerColor[]` arrays defined in `main.ino`.

Calibration constants (`colorAvgR_1[]`, `colorAvgG_1[]`, etc.) live in `main.ino` and are per-sensor. When re-calibrating, update those arrays. The current color list (in order) is: NO BALL, YELLOW, WHITE, RED, PINK, PURPLE, GREEN, ORANGE.

## Active Bug / In-Progress Spec

`display_points` in `points.cpp` garbles negative scores because C++ `%` returns a negative remainder for negative operands, and `writeDigitNum` doesn't handle negatives. The fix spec is at `.kiro/specs/negative-score-display-fix/` — tasks 2–4 are still open. Task 1 (observing the bug) is marked done; `main.ino` currently contains a halting test stub in `setup()` from that task that **must be reverted before normal operation**.

## Conventions

- **All global variables declared in `main.ino`**, passed by reference into module functions.
- Dual-player variables use `_1` / `_2` suffix: `stepper1`, `absAngle_2`, `hex_points1`.
- Functions: `camelCase`. Constants: `UPPER_SNAKE_CASE`. Local variables: `camelCase`.
- Module headers use `#pragma once`.
- One `.ino` sketch per folder (Arduino IDE requirement — folder name must match `.ino` filename).
- New experimental or calibration sketches go in their own subfolder; never edit `main/` for throwaway tests.

## I2C Addresses (Reference)

| Device | Address |
|---|---|
| TCA9548A mux | `0x70` |
| AS5600 magnetic encoder | `0x36` |
| 7-seg timer 1 | `0x71` |
| 7-seg points 1 | `0x72` |
| 7-seg timer 2 | `0x73` |
| 7-seg points 2 | `0x75` |
| Secondary Arduino Uno (circulation signal) | `0x09` |
