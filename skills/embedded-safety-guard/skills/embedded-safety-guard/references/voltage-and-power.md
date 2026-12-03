# Voltage Levels, Divider Math & Power Isolation

## 1. Board Logic Levels

| Board Family | Logic Voltage | Absolute Max GPIO Input | Notes |
| :--- | :--- | :--- | :--- |
| Arduino Uno / Nano (ATmega328P) | 5.0 V | Vcc + 0.5 V | Reads 3.3 V as HIGH reliably on most digital inputs (threshold ~3.0 V at 5 V Vcc) |
| ESP32 / ESP32-S3 | 3.3 V | 3.6 V | **Not 5 V tolerant.** Direct 5 V input risks permanent pin/SoC damage |
| Raspberry Pi Pico / Pico 2 W | 3.3 V | 3.6 V | **Not 5 V tolerant** |
| STM32F411 (Black Pill) | 3.3 V | 3.6 V (some pins 5 V tolerant) | Treat all pins as 3.3 V unless verified `FT` in datasheet |

## 2. Converting 5 V Signal to 3.3 V Input

Use either a bidirectional logic level shifter (preferred for high-speed UART, I2C, or SPI) or a resistive voltage divider for low-speed unidirectional lines (e.g., 9600 bps UART TX from Uno to ESP32 RX):

* **R1 (series, from 5 V TX to 3.3 V RX):** `1 kOhm`
* **R2 (pull-down, from 3.3 V RX to GND):** `2 kOhm`
* **Output Voltage:** `V_out = 5.0 V * (2 kOhm / (1 kOhm + 2 kOhm)) = 3.33 V`
* **Divider Current (at HIGH):** `I = 5.0 V / 3 kOhm = 1.67 mA`
* **Safety Margin Warning:** `3.33 V` leaves only a `0.27 V` margin below the `3.6 V` absolute maximum rating of ESP32/Pico pins. If the 5 V supply drifts higher under light load, this margin narrows further; use a dedicated logic level shifter for permanent builds or baud rates above 115200 bps.

## 3. Common Ground & Actuator Power

* **Common GND:** All communicating boards and power supplies must share a common GND reference; without it, UART/I2C signals float and produce garbled data.
* **Servo / Motor Rail:** Power actuators from a separate buck converter or battery rail rated for peak stall current, protected with an inline fuse. Connect actuator rail GND to MCU GND, never actuator V+ to MCU 5 V/3.3 V pins.
