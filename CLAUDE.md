# CLAUDE.md

## Project Overview

Protocol converter firmware for using Xiaoxiang Smart BMS with Ninebot Z10 EUC. Runs on Teensy (3.2/3.6/4.0) and ESP32 microcontrollers. Single Arduino sketch, no external dependencies beyond Arduino core libraries.

## Repository Structure

```
arduino_sketch/x2n_bms_converter/
  x2n_bms_converter.ino    # Entire firmware (single file, ~320 lines)
schemes/                    # Hardware wiring diagrams (JPG/PNG)
pictures/                   # Installation photos
teensyduino_patch_for_teensy_3.x/
  README.md                 # Historical UART patch docs (now integrated in code)
```

## Build & Upload

- **IDE:** Arduino IDE (no Makefile, no CLI build scripts)
- **Board targets:** Teensy 3.2, 3.6, 4.0, ESP32 (classic, NOT S2/S3)
- **CRITICAL:** Only 3.3V boards. 5V will damage the Ninebot controller.
- Board selection in Arduino IDE auto-defines `TEENSYDUINO` or `ESP32` macros
- Compile and upload via USB through Arduino IDE

## Architecture

The firmware is a byte-level serial protocol bridge between two UARTs:

| Interface | Baud | Protocol | Purpose |
|-----------|------|----------|---------|
| Serial1 | 115200 | Ninebot | EUC controller communication |
| Serial2 | 9600 | Xiaoxiang | BMS data collection |
| Serial | 115200 | Debug | Serial monitor output |

### Core data flow

1. Controller (Ninebot) sends battery status requests via Serial1
2. Firmware responds with data from `mem_bms[2][256]` memory model
3. BMS (Xiaoxiang) is polled every 125ms via Serial2
4. Parsed BMS responses update `mem_bms` arrays
5. Dual battery banks supported (addresses 0x11, 0x12)

### Key functions

- `collectorNine(char c)` / `collectorXiao(char c)` — State-machine packet assemblers
- `parseinNine()` — Handles controller requests, generates response packets
- `parseinXiao()` — Parses BMS data into memory model
- `genpacket(...)` — Builds Ninebot-format response packets
- `computeCheckNine()` / `computeCheckXiao()` — Checksum calculation
- `verifyNine()` / `verifyXiao()` — Packet CRC validation
- `set*()` functions (setVoltage, setCurrent, etc.) — Write parsed values into `mem_bms`

### Packet formats

**Ninebot:** `[0x5A][0xA5][len][saddr][daddr][cmd][maddr][data...][crc_lo][crc_hi]`
**Xiaoxiang:** `[0xDD][0xA5][len_hi][len_lo][data...][crc_lo][crc_hi][0x77]`

## Compile-Time Configuration

| Macro | Purpose |
|-------|---------|
| `ANALOG_MEASURE` | Enable analog voltage reading without BMS connected |
| `R_LOW` / `R_HIGH` | Voltage divider resistor values (units of 100 Ohm) |
| `TEENSYDUINO` | Auto-set by IDE for Teensy boards |
| `ESP32` | Auto-set by IDE for ESP32 boards |

Pin assignments differ by board (LED_PIN, ANALOG_VOLT_PIN, Serial1/2 pins) and are handled via `#ifdef` blocks.

## Testing

No automated test suite. Testing is done on physical hardware:
- Monitor debug output via Serial at 115200 baud
- LED blinks indicate packet activity
- Verify voltage, current, capacity, temperature readings in serial output

## Code Conventions

- All code in a single `.ino` file — do not split into headers
- Global state variables for protocol state machines (`c_state`, `x_state`)
- Circular buffer indexing with modulo arithmetic
- Bitwise operations for multi-byte data extraction (big-endian BMS data)
- Commented-out debug prints are intentional — leave them in place
- Arduino C++ style (setup/loop pattern, Serial library usage)

## Common Tasks

**Adding support for a new BMS register:** Add a `set*()` function that writes to the appropriate offset in `mem_bms`, call it from `parseinXiao()`.

**Adding a new controller response:** Add a case in `parseinNine()` and use `genpacket()` to build the response.

**Changing pin assignments:** Modify the `#ifdef TEENSYDUINO` / `#elif defined(ESP32)` blocks near the top of the file.
