# Hardware answers and bench checks (18 Nov 2026)

The values the board code uses live in **one header per node**: `config/board_config_node1.h` and `config/board_config_node2.h`, with the shared part in `config/board_config.h`. `tests/host/test_board_config.c` checks them against the spec and against each other.

Each value is tagged by where it comes from:

| Tag | Meaning |
|---|---|
| DOC | decided in the spec (`docs/uart.md`, the contract) |
| SHEET | the part's datasheet |
| CHOSEN | a free choice; any value that meets the comment works |
| BENCH | still to measure or confirm on the rig; the procedures are below |

Where an answer is unknown and safety depends on it, the default is the safe side.

## Decided

| Item | Value | Source |
|---|---|---|
| STM32 board | any Nucleo-64 (F401RE / F411RE / F446RE: same pinout); BENCH: read the board's name | DOC: "Nucleo", USART2 = ST-Link |
| ESP32 board, SDK | ESP32-DevKitC (WROOM-32), ESP-IDF v5.5.6 | DOC (design notes, firmware README) |
| Link | 115200 8N1; STM32 USART1 PA9 TX / PA10 RX; ESP32 UART2 GPIO16 RX / GPIO17 TX | DOC (`docs/uart.md` §1) |
| DS18B20 | one 1-Wire bus per node on PA0 (A0), 4.7 kΩ pull-up to 3.3 V, 12 bit | SHEET, CHOSEN (node as built) |
| I2C1 | PB8 SCL (D15), PB9 SDA (D14), 100 kHz; node 1: BME280 0x76/0x77, LCD PCF8574 0x27/0x3F, MPU6050 0x68 (optional) | CHOSEN, SHEET |
| Flowmeter | YF-S201: 450 pulses/L (F = 7.5 × Q); PB3 (D3, 5 V tolerant), interrupt on falling edges, no internal pull | SHEET, node as built |
| Pump | L298N channel A: IN1 PB5 (D4), IN2 PB4 (D5), ENA PB10 (D6) PWM 1 kHz, 12 V on the L298N | node as built |
| Heater | not fitted; its duty drives the « chauffe » LED on PA8 (D7) | node as built |
| Peltier | node 2: TEC1-12706 at 6 V × 2.8 A (17 W) on a relay, PA6 (D12); the duty becomes 10 s on/off windows, no on or off time under 1 s (`relay_window.c`) | node as built, CHOSEN |
| KSD301 status | PC817 optocoupler across the heater's + terminal: GPIO PC0 (A5) high = open = tripped, debounced 200 ms (not fitted) | CHOSEN |
| INA226 shunt (heater) | 75 mV / 50 A external shunt (1.5 mΩ), 30 A range; BENCH: the shunt's printed value | SHEET |
| Watchdog | IWDG 2 s | CHOSEN |

## Node wiring (node 1 as built, 18 Nov 2026)

The firmware follows this wiring (`config/board_config*.h`, checked by `tests/host/test_board_config.c`).

| Part | Nucleo-F401RE pin | Power | Notes |
|---|---|---|---|
| ESP32 UART2 | D8 PA9 → GPIO16 (RX2), D2 PA10 ← GPIO17 (TX2) | each board on its own USB | common GND |
| GY-BME280 | SDA D14 (PB9), SCL D15 (PB8) | 3.3 V | dry shelf; gives `ambient_1.T_amb` |
| LCD 16×2 + PCF8574 | SDA D14, SCL D15 (shared bus) | 5 V | see "I2C at 5 V" below |
| DS18B20 (all probes) | A0 (PA0), one row for every yellow wire, 4.7 kΩ to 3.3 V | 3.3 V | positions by ROM ID (below) |
| Flowmeter #1 (YF-S201) | D3 (PB3) | 5 V | see "Flowmeter signal" below |
| Leak sensor | A1 (PA1) | 3.3 V | pad on the floor of the containment tray |
| « chauffe » LED | D7 (PA8), 330 Ω, cathode to GND | n/a | brightness = heater duty |
| L298N | IN1 D4 (PB5), IN2 D5 (PB4), ENA D6 (PB10, jumper removed) | 12 V 2 A on the L298N, its GND tied to the breadboard GND | pump on OUT1 / OUT2 |

Pump direction: IN1 high, IN2 low. If it runs backwards, swap OUT1 / OUT2 or set `BOARD_PUMP_REVERSED 1`.

**Pump not armed.** `pio run -e node1_pump_off -t upload` flashes everything except the pump, which is held stopped and reported as duty 0. Use it until the loop is filled, because a pump must not run dry. Then flash `node1`, which starts the pump at 30 % in boot_safe.

### I2C at 5 V (check before leaving the BME280 powered)

The LCD's PCF8574 backpack is powered at 5 V and usually carries 4.7 kΩ pull-ups to its own 5 V on SDA / SCL. On the shared bus they pull the lines to about 4.5 V. That is fine for the STM32 (PB8 / PB9 are 5 V tolerant), but the BME280's limit is VDDIO + 0.3 V ≈ 3.6 V.

Measure SDA → GND with everything powered and the bus idle. Above 3.6 V, do one of these:
- fit a BSS138 level shifter between the 3.3 V bus and the LCD (the clean fix), or
- remove the backpack's two pull-up resistors, so the BME280 board's 10 kΩ pull-ups to 3.3 V remain. The PCF8574 at 5 V wants 3.5 V for a high, so it may then read the bus badly.

### Flowmeter signal

The YF-S201 output is pulled up to its 5 V supply inside the meter. PB3 is 5 V tolerant only while its internal pull-up / pull-down are off, so the firmware leaves the input floating (`INPUT`). The 10 k / 20 k divider (signal → 10 k → D3 → 20 k → GND, 3.3 V high) is still recommended: it protects the pin if the code or the pin ever changes.

## Before powering the heater: the KSD301's current (safety)

The contract says `heater_1.P_nominal` = 300 W, and the design notes say a 12 V heater. That is **25 A**.

A KSD301's contacts are typically rated **10 A** (resistive, AC). Breaking 25 A DC through it would arc and weld the contacts, and a welded thermostat no longer cuts at 60 °C.

Pick one before the first power-on:
1. **Contactor:** the KSD301 switches the coil of a relay or contactor rated for the heater's DC current (≥ 30 A DC), and the contactor's contacts carry the heater.
2. **Lower current:** a heater and supply whose current stays under the KSD301's DC rating, e.g. a 24 V supply for 12.5 A. Check the rating printed on the part.

Then test the cut before anything else (design notes). Heat the KSD301 with a heat gun with the heater energised. It must open at about 60 °C and close again at about 50 °C, and `cutoff_tripped` must go true within 200 ms.

## Bench procedures (BENCH)

**DS18B20 positions.**
1. At boot the firmware runs a 1-Wire Search ROM on PA0 and logs every ROM ID it finds (USART2 log: `pio device monitor -e node1`).
2. To map them, warm one probe at a time in your hand: the ID whose reading rises is that position.
3. Copy the 8 bytes into the position's `rom` in `board_config_node{1,2}.h`.

Until a position is filled, its ROM is all zero, so it is never valid and reads "missing". The interlocks then hold its actuator at 0: no heater without `T_top`, no Peltier without `T_drive` or `T_cold`.

**Flowmeter K-factor.**
1. Run the pump at a fixed duty into a measuring jug for 60 s.
2. Count the pulses (the firmware logs them).
3. K = pulses ÷ litres collected.

Do it twice, at 0.6 and 1.0 duty. YF-S201 parts differ by ±10 % from the datasheet's 450.

**INA226.** Read the shunt's printed rating, e.g. "75 mV 50 A" = 1.5 mΩ. Then compare `P_heater` at full duty with a clamp meter's current × the supply voltage.

**KSD301 polarity.** With the heater energised and the thermostat closed, PC0 (A5) must read low. Open the thermostat with the heat gun: PC0 must read high (`NODE1_CUTOFF_INPUT`, `NODE1_CUTOFF_TRIPPED_LEVEL 1` in `config/board_config_node1.h`).

## Board bring-up (PlatformIO)

The board code is `stm32/pio/` (STM32duino on `ststm32@20.0.0`). It compiles the portable, host-tested C (`stm32/node/app/`, `common/uart_proto/`) unchanged from where it lives. Run the host tests first (`tests/host/build.sh`): the board adds only pins and timing.

**Toolchain.** `pip install platformio`. If `pio` is not on the PATH, every command below also works as `python -m platformio …`. Run them from `firmware/stm32/pio/`. The first build downloads the ARM GCC and the STM32duino core.

| Environment | Board | What |
|---|---|---|
| `node1` | NUCLEO-F401RE | node 1 (site1): pump starts at 30 % in boot_safe |
| `node1_pump_off` | NUCLEO-F401RE | node 1 with the pump held at 0 and reported as duty 0 (loop not filled yet) |
| `node2` | NUCLEO-F401RE | node 2 (site2) |
| `node1_f411re`, `node2_f411re` | NUCLEO-F411RE | same code, other Nucleo-64 |
| `node1_f446re`, `node2_f446re` | NUCLEO-F446RE | same code, other Nucleo-64 |

**First power-on, in this order.**
1. `pio run -e node1_pump_off -t upload` over the board's ST-Link. The heater is not fitted, so its duty only drives the « chauffe » LED (PA8).
2. `pio device monitor -e node1` (USART2 on the ST-Link virtual COM port, 115200). At boot the firmware logs every DS18B20 ROM ID it finds on PA0: map them with the procedure above.
3. Status LEDs (`stm32/node/app/status_led.h`), one lit at a time: green blinking = boot_safe, green steady = remote, yellow steady = local_fallback, yellow blinking = vibration alarm, red blinking = a probe the mode needs is missing, red steady = SAFE (leak, or the KSD301 when fitted).
4. Fill the loop, then `pio run -e node1 -t upload`. On the same serial port, `pumptest` steps the pump through its test duties and `stop` ends the test.
5. Wire the ESP32 (UART table above) and check the chain from the laptop: `python scripts/demo.py hil` runs node 1 in the loop with the simulated rig, and `python scripts/demo.py scenario` runs the 8 demo steps.

Build check without a board (29 Nov 2026, Windows): `python -m platformio run -e node1 -e node1_pump_off -e node2` → 3 succeeded; node 1 uses 67.9 kB flash (13 %) and 3.6 kB RAM.
