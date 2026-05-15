# Implementation Plan

- [-] 1. Write bug condition exploration test
  - **Property 1: Bug Condition** - Negative Score Garbles Display
  - **CRITICAL**: Perform this step on UNFIXED code — failure confirms the bug exists
  - **DO NOT attempt to fix the code when the display misbehaves**
  - **GOAL**: Observe counterexamples that demonstrate the bug on hardware
  - **Scoped Manual PBT Approach**: Scope to the concrete failing cases — hard-code a negative `points1` value in `setup()` before calling `display_points`, upload to the Mega, and observe the 7-segment display
  - In `Detection-Display/main/main.ino`, temporarily set `points1 = -5` at the top of `setup()` and call `display_points(points1, hex_points1)` immediately after `hex_points1.begin(0x72)`
  - Upload to Arduino Mega and observe hex_points1 display — expect garbled or blank segments (not `-5`)
  - Repeat with `points1 = -15` — expect garbled output on multiple digit positions
  - Repeat with `points1 = -100` — expect all digit positions garbled or blank
  - **EXPECTED OUTCOME**: Display shows garbage or blank segments (this is correct — it proves the bug exists)
  - Document counterexamples observed (e.g., "`points1 = -5` → blank display; `points1 = -15` → random segments")
  - Revert the temporary hard-coded values after documenting
  - Mark task complete when test is performed, observed, and counterexamples are documented
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 2. Write preservation property tests (BEFORE implementing fix)
  - **Property 2: Preservation** - Non-Negative Score Display Unchanged
  - **IMPORTANT**: Follow observation-first methodology — observe on UNFIXED code first
  - In `Detection-Display/main/main.ino`, temporarily hard-code each value below in `setup()` and call `display_points(points1, hex_points1)` after `hex_points1.begin(0x72)`
  - Observe and record: `points1 = 0` → display shows `0` on unfixed code
  - Observe and record: `points1 = 5` → display shows `5` on unfixed code
  - Observe and record: `points1 = 25` → display shows `25` on unfixed code
  - Observe and record: `points1 = 100` → display shows `100` on unfixed code
  - These observed outputs are the baseline that the fix must preserve (from Preservation Requirements in design)
  - **EXPECTED OUTCOME**: All four cases display correctly on unfixed code (confirms baseline behavior)
  - Revert the temporary hard-coded values after documenting
  - Mark task complete when all four cases are observed and baseline is recorded
  - _Requirements: 3.1, 3.2, 3.3_

- [ ] 3. Fix negative score display in `display_points`

  - [ ] 3.1 Implement the fix in `Detection-Display/main/points.cpp`
    - Add `bool negative = (points < 0);` at the start of `display_points`
    - Replace `int final_score = points;` with `int val = abs(points);` (or use `(points < 0 ? -points : points)` to avoid needing an extra include)
    - Update all four digit extractions to use `val` instead of `final_score`: `ones = val % 10`, `tens = (val % 100) / 10`, `hundredths = (val % 1000) / 100`, `thousandths = (val % 10000) / 1000`
    - Replace the `writeDigitNum(0, thousandths)` call with a branch: if `negative`, call `hex_points.writeDigitRaw(0, 0x40)`; else call `hex_points.writeDigitNum(0, thousandths)`
    - _Bug_Condition: `isBugCondition(points)` where `points < 0` causes negative remainders passed to `writeDigitNum`_
    - _Expected_Behavior: minus sign (`0x40`) at position 0, `abs(points)` digits at positions 1, 3, 4_
    - _Preservation: all calls with `points >= 0` produce identical output to original function_
    - _Requirements: 2.1, 2.2, 2.3, 3.1, 3.2, 3.3, 3.4_

  - [ ] 3.2 Verify bug condition exploration test now passes
    - **Property 1: Expected Behavior** - Negative Score Displays Minus Sign and Absolute Value
    - **IMPORTANT**: Re-run the SAME manual tests from task 1 — do NOT change the test cases
    - Hard-code `points1 = -5` in `setup()`, upload fixed code, observe display
    - Hard-code `points1 = -15`, upload, observe display
    - Hard-code `points1 = -100`, upload, observe display
    - **EXPECTED OUTCOME**: Each case shows the correct negative value (e.g., `-5`, `-15`, `-100`) — confirms bug is fixed
    - Revert hard-coded values after verifying
    - _Requirements: 2.1, 2.2, 2.3_

  - [ ] 3.3 Verify preservation tests still pass
    - **Property 2: Preservation** - Non-Negative Score Display Unchanged
    - **IMPORTANT**: Re-run the SAME manual tests from task 2 — do NOT change the test cases
    - Hard-code each baseline value (`0`, `5`, `25`, `100`) in turn, upload fixed code, observe display
    - Compare observed output against the baseline recorded in task 2
    - **EXPECTED OUTCOME**: All four cases display identically to the baseline (confirms no regressions)
    - Revert hard-coded values after verifying

- [ ] 4. Checkpoint — Ensure all tests pass
  - Confirm task 3.2 passed: `-5`, `-15`, `-100` all display correctly with minus sign
  - Confirm task 3.3 passed: `0`, `5`, `25`, `100` all match the baseline from task 2
  - Run a live game session: allow a RED ball to bring a player's score negative; verify the display transitions cleanly from positive to negative and back
  - Verify both player displays (`hex_points1` and `hex_points2`) behave correctly since both call `display_points` via `classify` in `sensor.cpp`
  - Ask the user if any questions arise before closing the spec
