# Project Structure

## Root Layout

```
Detection-Display/
├── main/                          # Primary production sketch (use this)
├── main_FSM/                      # Alternative FSM-based implementation
├── main_nomagnspin_MULTI_*/       # Experimental variant (long-named folder)
├── old-mains/                     # Archived legacy implementations
├── 2arduino/                      # Multi-board communication experiments
│   ├── i2c/                       # Basic I2C master/slave
│   ├── i2c_dataexch/              # I2C data exchange (Mega ↔ Uno)
│   └── serial/                    # Serial communication (Mega ↔ Uno)
├── ball wheel calibration/        # Motor & encoder calibration sketches
├── colour sensing/                # RGB sensor calibration & data collection
│   └── ball rgb analysis/         # Python scripts + CSV data for color tuning
├── button/                        # Button input test sketch
├── hex/                           # 7-segment display test sketches
├── OLED/                          # OLED display experiments
├── mux/                           # I2C multiplexer (TCA9548A) tests
├── newmotor/                      # Motor control experiments
├── led_2/                         # LED experiments
├── pre_game_flush_balls/          # Pre-game ball flush routine
└── summer prototyping/            # Early prototyping sketches
```

## Main Sketch Module Layout

Each production sketch folder (`main/`, `main_FSM/`) follows the same modular structure:

| File | Responsibility |
|---|---|
| `main.ino` | Entry point — `setup()` and `loop()`, all global variables declared here |
| `vars.h` | Shared global declarations (currently minimal, vars live in `main.ino`) |
| `sensor.cpp/h` | RGB color sensing, LED control, voting-based ball classification |
| `spin.cpp/h` | Stepper motor control, AS5600 magnetic encoder reads, angle tracking |
| `countdown.cpp/h` | Game timer logic using `millis()` |
| `lcd.cpp/h` | Grove RGB LCD messages (start, game, win/loss/tie screens) |
| `points.cpp/h` | 7-segment display score output |
| `mux.cpp/h` | TCA9548A I2C multiplexer channel selection (`TCAsel()`) |

## Conventions

- **One sketch per folder** — each `.ino` file must be in a folder with the same name (Arduino IDE requirement)
- **Module headers use `#pragma once`** — no include guards
- **Global variables declared in `main.ino`**, passed by reference into module functions
- **Player channels**: player 1 = TCA channel 2, player 2 = TCA channel 7; always call `TCAsel()` before accessing any I2C device
- **Naming**: functions in camelCase (`spinRevs`, `getAbsAngle`), constants in UPPER_SNAKE_CASE (`STEPS_PER_REV`, `VOTING_WINDOW`), variables in camelCase (`absAngle_1`, `points2`)
- **Per-player suffix**: dual-player variables use `_1` / `_2` suffix (e.g., `stepper1`, `absAngle_2`)
- **Calibration data lives in `main.ino`** as `const` arrays — update these when re-calibrating sensors
- **Experimental/test code** goes in its own subfolder, never mixed into `main/`
