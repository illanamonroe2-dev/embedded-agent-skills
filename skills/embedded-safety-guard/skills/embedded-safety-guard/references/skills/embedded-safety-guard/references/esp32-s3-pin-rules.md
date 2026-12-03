# ESP32-S3 GPIO Safety Reference (Including N16R8 Octal PSRAM)

## Restricted / Avoid-by-Default GPIOs

| GPIO | Reason to Avoid | Risk if Used |
| :--- | :--- | :--- |
| **GPIO 35, 36, 37** | Reserved for Octal SPI Flash / Octal PSRAM on modules like ESP32-S3 N16R8 | Immediate crash, PSRAM init failure, or bootloop |
| **GPIO 48** | Hardwired to onboard addressable RGB LED on many ESP32-S3 DevKit boards | Signal contention or unexpected LED behavior |
| **GPIO 19, 20** | Native USB D- / D+ lines | Breaks USB serial/flashing while connected |
| **GPIO 0, 3, 45, 46** | Boot strapping pins | External pull-ups/pull-downs can prevent normal boot or alter flash voltage |

## Safer General-Purpose Choices

* Prefer **GPIO 4–18** and **GPIO 21, 38–42** for UART, I2C, SPI, and general digital I/O, verifying against the specific dev board schematic when available.
