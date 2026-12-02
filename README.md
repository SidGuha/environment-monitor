# Environment Monitor

Bare-metal C environment monitor on an RP2350B dev board. It reads temperature, humidity and light once a second, checks them against ranges you set on a keypad, shows everything on a TFT display, breathes an LED strip to show status, and logs every reading to an SD card.

## Features
- **Keypad setup:** after reset, enter a low and high limit for temperature, humidity and light. Each screen shows a suggested ideal range and the live reading.
- **Live monitor:** each reading, the **average of the last 5 readings**, the range, and a banner that says what's out of range.
- **LED status strip:** breathes **slow green** when everything is in range, **fast red** if something is above its range, and **fast yellow** if something is below it.
- **SD card logging:** every reading, the averages and the statuses are written to `DATA.CSV`.
- **Hysteresis:** a reading has to come back inside its range by a small margin before it counts as OK again, so the LEDs don't flicker at the edge.

## Hardware
| Part | Interface | Pins |
|---|---|---|
| RP2350B dev board | | |
| SHT40 temperature + humidity | I2C0 | SDA GP32, SCL GP33 |
| BH1750 light sensor | I2C1 | SDA GP14, SCL GP15, ADDR to GND |
| 2.2" TFT, ILI9341 (MSP2202) | SPI0 | CS GP17, SCK GP18, MOSI GP19, RESET GP20, DC GP16, VCC + LED to 3.3V |
| SD card (on the TFT's SD header) | SPI1 | CS GP25, MOSI GP31, MISO GP28 (10k pull-up to 3.3V), SCK GP30 |
| WS2812 LED strip | PIO | DIN GP29, 5V, GND |
| 4x4 keypad | GPIO | columns GP6-9, rows GP2-5 |

GP21 and GP26 are left unused because the board has pushbutton debounce capacitors on them, which break fast signals. All pins are set in `include/pins.h`.

## Controls
| Mode | Key | Does |
|---|---|---|
| Setup | `0-9` | type a number |
| | `*` | decimal point |
| | `C` | backspace |
| | `#` | accept and go to the next field (blank keeps the value shown) |
| | `A` | skip setup, keep the current ranges |
| Monitor | `A` | back to setup |
| | `B` | switch between readings and the ranges page |

## Building and flashing
The project uses [PlatformIO](https://platformio.org/) with the Pico SDK.
```
pio run --target upload --target monitor
```
Serial output (115200 baud) prints every reading, the averages, key presses and any sensor or SD errors.

Settings like the suggested ranges, hysteresis, LED count and brightness are in `include/config.h`.

## Data logging
Format the SD card as **FAT32**. Each run appends to `DATA.CSV`; a new file starts with a header row, and later runs add a `# new session` line.
```
time_ms,temp_c,rh_pct,light_lx,avg5_temp_c,avg5_rh_pct,avg5_light_lx,temp_status,rh_status,light_status
125000,23.41,38.20,152,23.38,38.05,150,OK,OK,LOW
```
If there's no card, the monitor keeps running and retries every 15 seconds.

## How it works
- **Main loop:** setup and monitor modes. Reads the sensors once a second, checks ranges, updates the averages, logs to SD and redraws the screen.
- **Timer interrupts:** the keypad is scanned every 5 ms and key events go into a circular-buffer queue. The LED strip is redrawn at 50 fps so the breathing stays smooth while the main loop is busy.
- **PIO:** generates the WS2812's 800 kHz bit timing in hardware.
- **Averages:** a 5-slot circular buffer per sensor; each new reading replaces the oldest.

## Project layout
| Path | What it is |
|---|---|
| `src/main.c` | setup / monitor state machine |
| `src/sensor_data.c` | range checks, hysteresis, 5-reading average |
| `src/display/` | TFT screens (`ui.c`) and display driver (`lcd.c`) |
| `src/input/` | keypad scanning and key event queue |
| `src/led/` | WS2812 driver and PIO program |
| `src/sensor/` | SHT40 and BH1750 drivers |
| `src/storage/` | SD card SPI driver and CSV logger |
| `lib/FatFs/` | FAT filesystem library |
| `include/` | headers, `pins.h`, `config.h` |
| `kicad/` | PCB schematic and layout (work in progress) |

## Credits
- **Course-provided lab code:** the TFT driver (`lcd.c`), the SD card driver (`diskio.c`), the keypad scanning scheme, the key queue template, and the starter files in `given/`.
- **FatFs** by ChaN: http://elm-chan.org/fsw/ff/
- **pico-examples** (Raspberry Pi): WS2812 PIO program and `put_pixel()`, repeating timers, I2C setup. https://github.com/raspberrypi/pico-examples
- **Pico SDK documentation:** https://www.raspberrypi.com/documentation/pico-sdk/
- **Datasheets:** [RP2350](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf), [BH1750FVI](https://www.digikey.com/en/products/detail/rohm-semiconductor/BH1750FVI-TR/2041441), [WS2812B](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf), [MSP2202 display](https://www.lcdwiki.com/2.2inch_SPI_Module_ILI9341_SKU:MSP2202)
- **SD card SPI notes** by ChaN: http://elm-chan.org/docs/mmc/mmc_e.html


