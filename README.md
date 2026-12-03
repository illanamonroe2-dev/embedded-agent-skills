# Embedded Agent Skills

Modular AI agent skills (`SKILL.md` format) focused on **embedded systems, microcontroller safety, and non-blocking firmware** for ESP32, ESP32-S3, Arduino, STM32, and Raspberry Pi Pico.

## Why This Exists

General-purpose AI coding assistants frequently generate dangerous embedded advice: connecting 5 V Arduino TX pins directly to 3.3 V ESP32 RX pins, powering servos from microcontroller regulators, using reserved Octal PSRAM pins on ESP32-S3, or blocking robot control loops with `delay()`.

These skills enforce hardware-first safety checks and real-world engineering constraints automatically.

## Included Skills

| Skill | Purpose |
| :--- | :--- |
| [`embedded-safety-guard`](skills/embedded-safety-guard/SKILL.md) | Enforces 3.3 V vs 5 V level-shifting math, common GND checks, actuator power isolation, ESP32-S3 N16R8 pin restrictions, and non-blocking `millis()` firmware patterns. |

## Before vs. After Example

* **Without skill:** *"Connect Uno Pin 11 (TX) directly to ESP32-S3 GPIO 35 (RX) and power the servo from the 5V pin, using `delay(1000)` between moves."*
* **With `embedded-safety-guard`:** Blocks GPIO 35 (Octal PSRAM conflict), routes 5 V TX through a `1 kOhm + 2 kOhm` divider (`3.33 V`, noting the `0.27 V` margin to `3.6 V`) or level shifter with common GND, isolates servo power with a fuse, and writes a `millis()` state machine.

## Installation

### Claude Code / Compatible Agent Tools

Clone this repository and copy the desired skill folder into your global or project-level skills directory:

```bash
git clone [https://github.com/illanamonroe2-dev/embedded-agent-skills.git](https://github.com/illanamonroe2-dev/embedded-agent-skills.git)

# Global (available across all projects)
cp -r embedded-agent-skills/skills/embedded-safety-guard ~/.claude/skills/

# Or project-specific
mkdir -p .claude/skills
cp -r embedded-agent-skills/skills/embedded-safety-guard .claude/skills/
