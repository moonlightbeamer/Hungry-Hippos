# Tech Stack

## Language & Platform
- **C++ / Arduino** — all source files are `.ino` (sketch entry points) or `.cpp`/`.h` (modules)
- Target boards: **Arduino Mega** (main game logic) and **Arduino Uno** (auxiliary/circulation)

## Libraries
| Library | Purpose |
|---|---|
| `AccelStepper` | Stepper motor control with acceleration profiles |
| `Wire` | I2C communication (800 kHz fast mode) |
| `SFE_ISL29125` | RGB color sensor driver |
| `Adafruit_GFX` + `Adafruit_LEDBackpack` | 7-segment display control |
| `Adafruit_NeoPixel` | NeoPixel LED control |
| `rgb_lcd` | Grove RGB LCD display |

## Build System
**Arduino IDE** — there is no CMake, Makefile, or PlatformIO config. Compilation and upload are done through the Arduino IDE GUI or `arduino-cli`.

### Common arduino-cli commands
```bash
# Compile a sketch (replace <board> and <port> as needed)
arduino-cli compile --fqbn arduino:avr:mega Detection-Display/main

# Upload to board
arduino-cli upload -p /dev/cu.usbmodem* --fqbn arduino:avr:mega Detection-Display/main

# Open serial monitor (9600 baud)
arduino-cli monitor -p /dev/cu.usbmodem* --config baudrate=9600
```

## No Automated Tests
Testing is manual and hardware-based. Individual calibration/test sketches live in their own subfolders (e.g., `colour sensing/`, `ball wheel calibration/`, `2arduino/`). Run them by uploading to the target board and observing Serial output or physical behavior.
