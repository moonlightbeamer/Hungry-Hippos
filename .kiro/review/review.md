# Code Review — Detection-Display/main

---

## main.ino

### Strengths
- Clear separation of setup phases with labeled comment blocks (`INITIALIZE HEX`, `INITIALIZE RGB SENSORS`, etc.)
- Blocking `while (!sensor.init())` loops in `setup()` are good — they prevent silent hardware failures
- Game state is simple and readable: `start` / `gameOver` booleans drive the top-level `loop()` branching
- Per-player symmetry is consistent — every operation is done for player 1 then player 2

### Weaknesses
- **All global variables live in `main.ino`** — the file is very long and mixes configuration constants, calibration data, hardware pin assignments, and runtime state with no separation
- **Calibration arrays are hardcoded** (`colorAvgR_1`, `colorAvgG_1`, etc.) — re-calibrating requires editing source code and re-flashing
- **`Serial.println("Sent 1 to circulation")`** fires every loop iteration — this will flood the serial monitor and slow the loop down noticeably
- **`startingMessage()`** is called for both LCDs but each call blocks for 3 seconds with `delay()` — the two LCDs run sequentially, not simultaneously, so the startup takes 6 seconds instead of 3
- **`gameOver` path has no reset** — once `gameOver == true` the sketch enters `while(1)` forever; there's no way to restart a game without power-cycling
- **`points1` / `points2` can go negative** (RED ball = -5) but the 7-segment display code doesn't handle negative numbers
- **`TCAsel(player1)` before `countdown()`** is misleading — `countdown()` only touches hex displays which are not behind the mux; the `TCAsel` call there is unnecessary and confusing
- **`vars.h` is empty** — it exists but does nothing; all vars are in `main.ino`

### TODOs
- [ ] Move pin assignments and motor constants into a dedicated `config.h`
- [ ] Move calibration arrays into `config.h` or a separate `calibration.h` so they can be updated without touching game logic
- [ ] Remove or throttle the per-loop `Serial.println("Sent 1/0 to circulation")` — print only on state change
- [ ] Fix the dual-LCD startup so both display simultaneously (call `startingMessage` once with shared timing, or restructure to avoid blocking `delay()`)
- [ ] Add a game reset path instead of `while(1)` — at minimum, a hardware reset button
- [ ] Handle negative scores in display logic

---

## sensor.cpp / sensor.h

### Strengths
- `remove_void_sample()` correctly discards the first garbage reading on startup
- `sample_scaled_RGB()` cleanly maps raw sensor values to 0–255 using `map()` + `constrain()` — good defensive coding
- Voting-based classification over a 500 ms window is a solid approach for noisy sensor readings; it's more robust than a single sample
- Euclidean distance in RGB space is a reasonable nearest-centroid classifier for this use case
- Dynamic allocation of `counts[]` with `new`/`delete` is correctly paired

### Weaknesses
- **`classify()` signature is extremely long** — 17 parameters. This is hard to read, call, and maintain
- **`light_LED()` is called inside the voting loop** on every 5 ms iteration — `digitalWrite(pin, HIGH)` every 5 ms is redundant; the LED state doesn't change
- **`light_LED_OLD()` is dead code** — the NeoPixel version is never called anywhere in `main.ino`
- **Player identification logic is inverted in the print statement**: `if (player == 2)` prints "PLAYER 1" and `if (player == 7)` prints "PLAYER 2" — this works but is confusing and fragile; if mux channels ever change, the print will be wrong
- **No "no ball" confidence threshold** — if the closest centroid is still far away (e.g., unknown object), it still classifies and awards/deducts points
- **`sqrt()` called on every sample in the voting loop** — can be avoided by comparing squared distances instead, which is faster on a microcontroller

### TODOs
- [ ] Introduce a `SensorConfig` struct to bundle per-sensor calibration data and reduce the 17-parameter signature
- [ ] Move `light_LED()` call outside the voting loop — call it once before the loop starts
- [ ] Remove `light_LED_OLD()` dead code
- [ ] Replace player channel number with a player index (1 or 2) passed explicitly, separate from the mux channel
- [ ] Add a max-distance threshold to reject classifications when no ball is confidently detected
- [ ] Replace `sqrt()` with squared-distance comparison in the inner loop

---

## spin.cpp / spin.h

### Strengths
- `spinRevs()` is clean and simple — `moveTo()` + `while (distanceToGo() != 0)` is the correct blocking pattern for AccelStepper
- `isMagnetOK()` correctly checks all three status bits (MD, ML, MH) and only returns true when field strength is in range
- `as5600Connected()` is a clean I2C presence check using ACK detection
- `getRelativeAngle()` correctly handles the negative wrap-around case
- `spinBackToZero()` uses a rate-limited debug print (every 1 second) — good practice

### Weaknesses
- **`getAbsAngle()` reads low byte before high byte** — the AS5600 datasheet recommends reading the high byte (0x0C) first to latch the value atomically; reading low first can give a split reading if the angle changes between the two reads
- **`checkRotated90()` logic is questionable** — it checks `abs(direction * delta - CHECKPOINT) <= 1.0` which only returns true if the delta is almost exactly 90°, not "at least 90°". A ball that overshoots slightly will return false
- **`checkMagnetPresence()` is dead code** — it's defined but never called in `main.ino` (replaced by `as5600Connected()` + `isMagnetOK()`)
- **`spinBackToZero()` tolerance check is fragile** — `abs(relAngle) <= TOLERANCE` with 0.5° tolerance may never trigger if the motor overshoots and oscillates around 0°; there's no timeout fallback
- **Large block of commented-out code** (`spinMagn`, `spinMagnI2C`, `angleDifference`) — this is dead code that should be removed or moved to an archive branch
- **`getAbsAngle()` uses local variables with the same names as globals in `main.ino`** (`lowbyte`, `highbyte`, `rawAngle`) — shadowing globals silently; the globals in `main.ino` are never actually updated by this function

### TODOs
- [ ] Fix byte read order in `getAbsAngle()` — read 0x0C (high) before 0x0D (low)
- [ ] Fix `checkRotated90()` to use `>=` (at least 90°) rather than exact match within 1°
- [ ] Remove `checkMagnetPresence()` dead code
- [ ] Add a timeout to `spinBackToZero()` so it doesn't spin forever if the encoder loses the magnet
- [ ] Delete all commented-out `spinMagn` / `spinMagnI2C` / `angleDifference` blocks
- [ ] Remove the shadowing globals (`lowbyte`, `highbyte`, `rawAngle`) from `main.ino` since they're only used locally inside `getAbsAngle()`

---

## countdown.cpp / countdown.h

### Strengths
- Non-blocking design using `millis()` is correct — does not use `delay()`, so the loop keeps running
- Displays "DONE" on both timers when time expires — good UX symmetry
- `mini_countdown()` and `countdown()` share the same pattern, making them easy to understand together

### Weaknesses
- **`mini_countdown()` is never called** in `main.ino` — it's dead code in the production sketch
- **`countdown()` can return without a value** — if `currentMillis - previousMillis < 1000`, the function falls through without returning anything. This is undefined behavior in C++
- **Duplicate display code** — the 6 lines that write digits to a hex display are copy-pasted for `hex_timer1` and `hex_timer2`; a helper like `writeTime(hex, min10, min1, sec10, sec1)` would eliminate the duplication
- **ASCII codes used as magic numbers** — `writeDigitAscii(0, 68)` for 'd', `writeDigitAscii(1, 79)` for 'o', etc. are not readable; use character literals like `'D'`, `'O'`, `'N'`, `'E'`
- **`mini_countdown()` modifies `start` by reference** but `countdown()` does not take `start` as a parameter — the two functions have inconsistent interfaces

### TODOs
- [ ] Add `return false;` at the end of `countdown()` to fix the missing return path
- [ ] Remove or integrate `mini_countdown()` — it's unused
- [ ] Extract a `writeTimeToHex(Adafruit_7segment&, uint, uint, uint, uint)` helper to remove copy-paste
- [ ] Replace raw ASCII integer codes with character literals (`'D'`, `'O'`, `'N'`, `'E'`, `'G'`)

---

## lcd.cpp / lcd.h

### Strengths
- Functions are small and single-purpose — each screen state has its own function
- Color feedback on win/loss/tie (green/red/blue backlight) is a nice UX touch
- Clean use of `lcd.setRGB()` to communicate game outcome visually

### Weaknesses
- **`startingMessage()` uses `delay(1000)` three times** — blocks the entire MCU for 3 seconds; nothing else can run (motors, sensors, timers) during this time
- **`win()`, `loss()`, `tie()` use `lcd.setCursor(0, 2)`** — the Grove 16x2 LCD only has rows 0 and 1; row 2 doesn't exist. The score will never display
- **`gameScreen()` displays static labels ("TIME", "POINTS") but no actual values** — the live timer and score values are not shown on the LCD, only on the hex displays
- **`lcd.clear()` on every `gameScreen()` call** — `gameScreen()` is called every loop iteration, so the LCD is cleared and rewritten constantly, causing visible flicker
- **`startingMessage()` always returns `true`** — the return value is meaningless; the function could just be `void`

### TODOs
- [ ] Replace `delay()`-based countdown in `startingMessage()` with a `millis()`-based non-blocking version
- [ ] Fix `setCursor(0, 2)` → `setCursor(0, 1)` in `win()`, `loss()`, `tie()` so scores actually display
- [ ] Update `gameScreen()` to show live time and score values, not just static labels
- [ ] Only call `lcd.clear()` when the displayed content actually changes, not every loop
- [ ] Change `startingMessage()` return type to `void` or make the return value meaningful

---

## points.cpp / points.h

### Strengths
- Straightforward digit extraction logic
- Correctly calls `writeDisplay()` after writing all digits

### Weaknesses
- **`display_points()` is never called** in `main.ino` — `classify()` calls `hex_points.print(points)` directly, making this function dead code
- **Doesn't handle negative scores** — if `points` is negative, the modulo arithmetic produces wrong digits and no minus sign is shown
- **Serial.println() on every digit** — prints 4 lines to serial every time points are displayed; this is debug noise that was never cleaned up
- **Manual digit extraction** — `hex_points.print(points)` (already used in `sensor.cpp`) does this automatically and handles more cases; the manual approach here is unnecessary

### TODOs
- [ ] Either use `display_points()` consistently everywhere, or delete it and keep `hex_points.print()` in `classify()`
- [ ] Remove the `Serial.println()` debug lines
- [ ] Add negative number handling if keeping this function

---

## mux.cpp / mux.h

### Strengths
- Clean and minimal — does exactly one thing
- Bounds check (`if (i2c_bus > 7) return`) prevents writing invalid values to the mux
- `#define MUX_ADDR 0x70` keeps the address in one place

### Weaknesses
- **No error checking on `Wire.endTransmission()`** — if the mux doesn't ACK, the function silently succeeds and subsequent I2C calls will talk to the wrong device
- **No way to deselect all channels** — sending `Wire.write(0)` would deselect all channels, which is useful for isolating the bus, but there's no `TCAdesel()` or equivalent
- **`MUX_ADDR` defined in `.cpp` not `.h`** — if another file ever needs the address, it has to hardcode it again

### TODOs
- [ ] Check return value of `Wire.endTransmission()` and log a warning if it's non-zero
- [ ] Add a `TCAdesel()` function that writes 0 to disable all channels
- [ ] Move `MUX_ADDR` to `mux.h` as a `constexpr` or `#define` so it's accessible project-wide
