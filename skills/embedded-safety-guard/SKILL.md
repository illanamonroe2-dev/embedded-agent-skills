---
name: embedded-safety-guard
description: Enforce hardware safety, voltage-level compatibility, pinout constraints, and non-blocking firmware patterns for ESP32, ESP32-S3, Arduino Uno, STM32, and Raspberry Pi Pico projects. Use whenever generating wiring tables, multi-board serial/I2C/SPI connections, servo/motor power circuits, or embedded C++/Arduino firmware.
---

# Embedded Safety Guard

Follow this checklist strictly before outputting any wiring diagram, pin assignment, or microcontroller firmware.

## 1. Mandatory Pre-Code Safety Audit

Before writing firmware or telling the user to connect wires, verify and explicitly state:

1. **Logic Voltage Match:** Identify the logic level of every board (5 V for Arduino Uno/Mega; 3.3 V for ESP32, ESP32-S3, STM32, Raspberry Pi Pico). Never connect a 5 V TX/output directly to a 3.3 V RX/input. Read `references/voltage-and-power.md` for required level shifting, resistor divider math, and safety margins.
2. **Common Ground (GND):** Whenever two or more boards or separate power rails share signals, explicitly require connecting their GND lines together.
3. **Actuator Power Isolation:** Never power servos, DC motors, or relays directly from a microcontroller's 5 V or 3.3 V regulator pin. Require a dedicated power rail with a fuse and shared GND.
4. **Board-Specific Pin Restrictions:** Before assigning GPIOs on ESP32-S3 (especially N16R8 Octal PSRAM modules), read `references/esp32-s3-pin-rules.md` to avoid boot failures and PSRAM conflicts.

## 2. Non-Blocking Firmware Rules

When writing Arduino/ESP32 C++ firmware:

1. Replace `delay()` in control, communication, or sensor loops with non-blocking `millis()` state machines so emergency stops (`STOP`) and serial commands remain responsive.
2. Provide complete, compilable files rather than partial snippets.
3. Separate multi-board projects into distinct sketch folders (each `.ino` file inside a folder with the exact same name).
4. Include a concise wiring table and a minimal hardware smoke-test step before adding complex features.

## 3. Honesty & Margin Reporting

* Include exact units (`V`, `mA`, `A`, `kOhm`, `ms`) for every calculation.
* If a working circuit has a narrow voltage or current margin, state the margin explicitly and explain under what condition it can fail.
* Never claim firmware or wiring was tested on physical hardware unless the user reported the test result.
