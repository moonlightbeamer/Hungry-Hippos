# Bugfix Requirements Document

## Introduction

The `display_points` function in `points.cpp` uses modulo (`%`) and integer division (`/`) to extract individual digits from the score for display on the Adafruit 7-segment display. In C++, the `%` operator on negative integers yields a negative remainder (e.g., `-5 % 10 == -5`). This means when a player's score goes negative (which is possible — the RED ball color awards `-5` points), `writeDigitNum` is called with negative digit values that the Adafruit LEDBackpack library does not handle, resulting in garbled or blank digit output on the 7-segment display.

## Bug Analysis

### Current Behavior (Defect)

1.1 WHEN a player's score is negative THEN the system passes negative digit values to `writeDigitNum`, producing garbled or blank segments on the 7-segment display

1.2 WHEN a player's score is a negative value whose absolute value is less than 10 (e.g., -5) THEN the system displays nothing meaningful — the ones digit receives a negative number and the remaining digits receive zero, with no negative sign shown

1.3 WHEN a player's score is a negative value with multiple digits (e.g., -15) THEN the system computes incorrect digit values for all positions due to negative modulo results, displaying wrong or blank digits across the display

### Expected Behavior (Correct)

2.1 WHEN a player's score is negative THEN the system SHALL display a leading minus sign on the 7-segment display followed by the absolute value of the score

2.2 WHEN a player's score is a negative single-digit magnitude (e.g., -5) THEN the system SHALL display `-5` correctly on the 7-segment display without garbling

2.3 WHEN a player's score is a negative multi-digit magnitude (e.g., -15) THEN the system SHALL display `-15` correctly on the 7-segment display with all digits accurate

### Unchanged Behavior (Regression Prevention)

3.1 WHEN a player's score is zero THEN the system SHALL CONTINUE TO display `0` correctly on the 7-segment display

3.2 WHEN a player's score is a positive single-digit value (e.g., 5) THEN the system SHALL CONTINUE TO display the correct digit on the 7-segment display

3.3 WHEN a player's score is a positive multi-digit value (e.g., 25, 100) THEN the system SHALL CONTINUE TO display all digits correctly on the 7-segment display

3.4 WHEN `display_points` is called from `classify` in `sensor.cpp` after a ball is detected THEN the system SHALL CONTINUE TO update the display immediately with the new score value
