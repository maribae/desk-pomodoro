# desk-pomodoro
Physical Pomodoro timer built on an Elegoo Uno R3 (Arduino-compatible) with an LCD display, since a browser tab timer is easy to ignore, but a little box on your desk counting down is not.

## How it works
1. **Firmware (Arduino/C++)** — runs on the Elegoo board. Manages the timer state machine, reads input from a button and potentiometer, and drives the LCD.
2. **Server (Python)** — listens over serial for session-complete events, logs them locally, and computes stats such as sessions today, streak and average length that get sent back to the device.

