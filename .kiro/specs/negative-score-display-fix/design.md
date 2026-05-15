# Negative Score Display Fix — Bugfix Design

## Overview

The `display_points` function in `Detection-Display/main/points.cpp` extracts individual digits
from a score using C++ `%` and `/`. In C++, `%` on a negative integer yields a negative remainder
(e.g., `-5 % 10 == -5`). When a player's score goes negative — possible because the RED ball
awards `-5` points — `writeDigitNum` receives negative digit values that the Adafruit LEDBackpack
library does not handle, producing garbled or blank segments on the 7-segment display.

The fix is minimal: take the absolute value of the score before digit extraction, and write a
minus sign to the leftmost digit position when the score is negative.

## Glossary

- **Bug_Condition (C)**: The condition that triggers the bug — `display_points` is called with a
  negative `points` value, causing negative remainders to be passed to `writeDigitNum`
- **Property (P)**: The desired behavior when the score is negative — a leading minus sign is shown
  followed by the correct absolute-value digits
- **Preservation**: Existing correct display behavior for zero and positive scores that must remain
  unchanged by the fix
- **`display_points`**: The function in `Detection-Display/main/points.cpp` that writes individual
  digits to an `Adafruit_7segment` display using `writeDigitNum` and `writeDisplay`
- **`writeDigitNum(pos, digit)`**: Adafruit LEDBackpack method that writes a single decimal digit
  (0–9) to a display position; behavior is undefined for negative digit values
- **`writeDigitRaw(pos, bitmask)`**: Adafruit LEDBackpack method that writes raw segment bitmask;
  used to render the minus sign (`0x40`) at position 0
- **digit positions**: The 4-digit 7-segment display uses positions 0 (leftmost), 1, 3, 4
  (position 2 is the colon separator and is skipped)

## Bug Details

### Bug Condition

The bug manifests when `display_points` is called with a negative `points` value. The C++ `%`
operator returns a negative remainder for negative operands, so every digit extracted via
`final_score % 10`, `final_score % 100 / 10`, etc. is negative or zero when `final_score < 0`.
`writeDigitNum` receives these invalid values and the display shows garbled or blank output.

**Formal Specification:**
```
FUNCTION isBugCondition(points)
  INPUT: points of type int
  OUTPUT: boolean

  RETURN points < 0
END FUNCTION
```

### Examples

- Score = `-5`: `ones = -5 % 10 = -5` → `writeDigitNum(4, -5)` — invalid; display garbled or blank
- Score = `-15`: `ones = -15 % 10 = -5`, `tens = -15 % 100 / 10 = -1` → both digits invalid
- Score = `-100`: all three non-zero digit positions receive negative values
- Score = `0`: `ones = 0`, all positions zero — unaffected (not a bug condition)
- Score = `25`: `ones = 5`, `tens = 2` — unaffected (not a bug condition)

## Expected Behavior

### Preservation Requirements

**Unchanged Behaviors:**
- Score = `0` SHALL continue to display `0` correctly (ones digit = 0, others blank/zero)
- Positive single-digit scores (e.g., `5`) SHALL continue to display the correct digit
- Positive multi-digit scores (e.g., `25`, `100`) SHALL continue to display all digits correctly
- `display_points` called from `classify` in `sensor.cpp` after ball detection SHALL continue to
  update the display immediately with the new score

**Scope:**
All calls to `display_points` with `points >= 0` must be completely unaffected by this fix.
Only the negative-score code path changes.

## Hypothesized Root Cause

The root cause is a single, well-understood language behavior:

1. **C++ signed integer modulo returns negative remainders for negative operands**: The expression
   `(-5) % 10` evaluates to `-5` in C++ (remainder has the sign of the dividend). The current
   code passes `final_score` directly into `%` without guarding against negative values, so every
   digit extraction produces an invalid negative value when the score is negative.

2. **No negative-sign rendering**: The display logic has no branch for negative scores and no call
   to render a minus sign character, so even if digits were corrected there would be no visual
   indication that the score is negative.

3. **`writeDigitNum` has no negative input handling**: The Adafruit LEDBackpack library's
   `writeDigitNum` is documented for digit values 0–9 only. Passing a negative value produces
   undefined segment output (typically blank or garbage).

## Correctness Properties

Property 1: Bug Condition — Negative Score Displays Minus Sign and Absolute Value

_For any_ call to `display_points` where `isBugCondition(points)` is true (i.e., `points < 0`),
the fixed function SHALL write a minus sign (`0x40` bitmask) to display position 0 and write the
correct decimal digits of `abs(points)` to the remaining positions, producing a readable negative
score on the 7-segment display.

**Validates: Requirements 2.1, 2.2, 2.3**

Property 2: Preservation — Non-Negative Score Display Unchanged

_For any_ call to `display_points` where `isBugCondition(points)` is false (i.e., `points >= 0`),
the fixed function SHALL produce exactly the same digit output as the original function, preserving
correct display behavior for zero and all positive scores.

**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

## Fix Implementation

### Changes Required

**File**: `Detection-Display/main/points.cpp`

**Function**: `display_points`

**Specific Changes**:

1. **Negative guard and absolute value**: At the start of digit extraction, check `points < 0` and
   work with `abs(points)` for all `%` and `/` operations.

2. **Minus sign rendering**: When `points < 0`, call `writeDigitRaw(0, 0x40)` to render a minus
   sign at position 0 (leftmost digit) instead of `writeDigitNum(0, thousandths)`.

3. **Positive path unchanged**: When `points >= 0`, the existing `writeDigitNum(0, thousandths)`
   call remains as-is, preserving current behavior.

**Sketch of the fix** (pseudocode):
```
void display_points(int points, Adafruit_7segment& hex_points) {
  bool negative = (points < 0);
  int val = abs(points);          // safe for all digit extraction

  int ones        = val % 10;
  int tens        = (val % 100) / 10;
  int hundredths  = (val % 1000) / 100;
  int thousandths = (val % 10000) / 1000;

  hex_points.writeDigitNum(4, ones);
  hex_points.writeDigitNum(3, tens);
  hex_points.writeDigitNum(1, hundredths);

  if (negative) {
    hex_points.writeDigitRaw(0, 0x40);   // minus sign segment bitmask
  } else {
    hex_points.writeDigitNum(0, thousandths);
  }

  hex_points.writeDisplay();
}
```

Note: `abs()` is available via `<stdlib.h>` which is already included in `main.ino`. For use
directly in `points.cpp`, include `<stdlib.h>` or use the conditional `(points < 0 ? -points : points)`.

## Testing Strategy

### Validation Approach

Testing is manual and hardware-based (no automated test framework on Arduino). The strategy
follows two phases: first observe the bug on unfixed hardware, then verify the fix and confirm
no regressions.

### Exploratory Bug Condition Checking

**Goal**: Observe the garbled/blank display on unfixed code to confirm the root cause before
applying the fix.

**Test Plan**: Temporarily hard-code a negative score in `main.ino` (e.g., set `points1 = -5`
before calling `display_points`) and upload to the Mega. Observe the 7-segment display output.

**Test Cases**:
1. **Single negative digit** (`points = -5`): observe display — expect garbled or blank output on
   unfixed code, confirming `writeDigitNum` receives `-5`
2. **Multi-digit negative** (`points = -15`): observe display — expect garbled output on multiple
   digit positions on unfixed code
3. **Large negative** (`points = -100`): observe display — expect all digit positions garbled on
   unfixed code

**Expected Counterexamples**:
- Display shows blank segments or random segment patterns instead of a readable number
- Confirms that `writeDigitNum` does not handle negative digit values

### Fix Checking

**Goal**: Verify that for all inputs where the bug condition holds, the fixed function produces
the correct display output.

**Pseudocode:**
```
FOR ALL points WHERE isBugCondition(points) DO   // points < 0
  display_points_fixed(points, hex_points)
  ASSERT minus sign visible at position 0
  ASSERT digits of abs(points) visible at positions 1, 3, 4
END FOR
```

**Manual Test Cases** (upload fixed code, hard-code each value, observe display):
1. `points = -5` → display shows `-5` (minus at pos 0, `5` at pos 4)
2. `points = -15` → display shows `-15` (minus at pos 0, `1` at pos 3, `5` at pos 4)
3. `points = -100` → display shows `-100`
4. `points = -999` → display shows `-999` (largest 3-digit negative representable with minus sign)

### Preservation Checking

**Goal**: Verify that for all inputs where the bug condition does NOT hold (`points >= 0`), the
fixed function produces the same display output as the original function.

**Pseudocode:**
```
FOR ALL points WHERE NOT isBugCondition(points) DO   // points >= 0
  ASSERT display_points_original(points) == display_points_fixed(points)
END FOR
```

**Manual Test Cases** (upload fixed code, hard-code each value, observe display):
1. `points = 0` → display shows `0` (unchanged from original)
2. `points = 5` → display shows `5` (unchanged)
3. `points = 25` → display shows `25` (unchanged)
4. `points = 100` → display shows `100` (unchanged)
5. Live game run: score accumulates via ball detection — verify display updates correctly after
   each ball, including after a RED ball brings score to a positive value then back to negative

### Unit Tests

- Hard-code `points1 = -5` in `setup()`, call `display_points(points1, hex_points1)`, observe display
- Hard-code `points1 = -15`, verify `-15` shown
- Hard-code `points1 = 0`, verify `0` shown (regression)
- Hard-code `points1 = 25`, verify `25` shown (regression)

### Property-Based Tests

Property-based testing is not applicable in this hardware-only environment. The properties are
validated manually across representative input ranges:
- Negative values: `-1` through `-999` (spot-check boundary and mid-range values)
- Zero: `0`
- Positive values: `1` through `9999` (spot-check; existing behavior already validated in field)

### Integration Tests

- Full game run: allow RED ball to reduce a player's score below zero; verify the 7-segment
  display transitions cleanly from a positive score to a negative score display
- Verify that after a negative score is displayed, subsequent ball detections (positive-point
  balls) correctly update the display back toward zero and into positive territory
- Verify both player displays (hex_points1 and hex_points2) behave correctly since both call
  `display_points` via `classify` in `sensor.cpp`
