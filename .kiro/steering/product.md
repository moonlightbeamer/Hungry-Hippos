# Product Overview

This is a two-player interactive ball detection and scoring game system built on Arduino hardware. Players insert colored balls into a wheel/carousel mechanism; the system detects each ball's color using RGB sensors, spins the wheel with stepper motors, and updates scores and game state on multiple displays in real time.

## Core Functionality
- Colored ball detection via RGB sensors with voting-based classification
- Stepper motor control for spinning the ball wheel/carousel
- Real-time score tracking and display across 7-segment and LCD displays
- Countdown timer for timed game rounds
- Dual-player support with independent sensor/motor/display chains

## Hardware Platform
- Primary controller: Arduino Mega (main game logic)
- Secondary controller: Arduino Uno (auxiliary tasks, multi-board setups)
- Communication between boards via I2C or serial
- I2C multiplexer (TCA9548A) manages multiple I2C devices on shared bus
