![Bruce Main Menu](./media/pictures/bruce_banner.jpg)

# Bruce Firmware — Metalio E-Ink4-Plus Port (ESP32-S31)

A hardware-verified port of [**Bruce Firmware**](https://github.com/BruceDevices/firmware) (v1.17 base) to the **Metalio E-Ink4-Plus** (4.7" parallel E-Paper, dual-core RISC-V **ESP32-S31NRV16** @ 320 MHz, 16 MB Flash, 16 MB Octal PSRAM), built using hardware documentation and panel timing references from [CloudZao/Metalio-E-INK4-Plus](https://github.com/CloudZao/Metalio-E-INK4-Plus).

---

## Hardware Support Matrix (Verified on Rev V1.4)

| Subsystem | Hardware | Status | Notes |
|---|---|---|---|
| **MCU & Memory** | ESP32-S31NRV16 (320 MHz, 16 MB Flash, 16 MB Octal PSRAM) | Supported | ~112 KB free internal heap + ~14.66 MB free PSRAM |
| **Display** | 4.7" Parallel 8-bit E-Paper (`E0470A14-AF` / `ED047TC2`, 1216×684) | Supported | Native 20 MHz PCLK / 85 Hz EPDiy driver, 2× integer-scaled 608×342 landscape canvas, TPS65185 & SY7636A PMIC auto-detect, high-contrast black-ink UI tone mapping (`VCOM = 1600 mV`) |
| **Touchscreen** | FT6336U (`0x38`, `INT` on GPIO 5, `RST` on TCA9555 P1.2) | Supported | `G_MODE = 0x00` + falling-edge ISR + 20 ms fallback PSRAM `touch_feed` task; wake-on-touch without swallowed taps; supports Bruce touch zones, tap-to-select lists, grid menu, footer, and on-screen keyboard |
| **Bezel Virtual Keys** | FT6336U cover keys (`HOME`, `PREV`, `NEXT` @ `rawY ≈ 1600`) | Supported | Short `HOME` = Back, long `HOME` (≥600 ms) = full E-Paper clear/de-ghost refresh, `PREV` / `NEXT` = navigation |
| **Physical Buttons** | `BOOT` (GPIO 61) + `VOL+`, `VOL-`, `POWER` (TCA9555 Port 1) | Supported | `BOOT` = Select, `VOL+`/`VOL-` = Prev/Next, short `POWER` = Back/Wake, hold `POWER` (≥2.5 s) = clean shutdown pulse train |
| **Frontlight** | Dual-channel Cool/Warm LEDC PWM (GPIO 6 / GPIO 7, YX6016N) | Supported | **Hard-capped at ≤10% PWM duty (`≤102/1023`)** at compile time and runtime to protect the LED driver |
| **Wi-Fi** | On-chip Wi-Fi 6 (2.4 GHz STA / AP / WebUI / scans / tools) | Supported | Coexists cleanly with BLE via PSRAM offload |
| **BLE** | On-chip BLE 5.4 (NimBLE) | Supported | Extended-advertising legacy-PDU shim + PSRAM allocation wrapper for ESP-IDF 6.x `libbt.a` |
| **MicroSD Storage** | 4-bit SDMMC Slot 0 (CLK 24, CMD 25, D0–D3 20–23) | Supported | Non-destructive: all Bruce configs/writes are isolated inside `/.Bruce/`, `format_if_mount_failed=false` |
| **Internal Storage** | LittleFS (~11.7 MB partition) | Supported | Full File Manager & WebUI support |
| **Battery & Charger** | BQ27220 fuel gauge (`0x55`) + CX25601N charger (`0x6B`) | Supported | Live voltage, current, SoC %, and charging status |
| **RTC** | PCF8563 (`0x51`) | Supported | Shared I2C1 bus (`GPIO 0 / 1`), persistent clock + NTP sync |
| **GPS / IR / Sub-GHz RF / NRF24 / LoRa / RFID / iButton** | *Not present on Metalio E-Ink4-Plus PCB* | Unsupported (no hardware) | Unconfigured pins default to `GPIO_NUM_NC` (`-1`) with conflict guards so `GPIO 0 / 1` (`I2C1`) can never be clobbered |

---

## Controls & Navigation

| Action | Touchscreen | Bezel Keys | Physical Buttons |
|---|---|---|---|
| **Previous / Next** | Tap left/right third or `PREV` / `NEXT` footer | `PREV` / `NEXT` | `VOL+` / `VOL-` |
| **Select / Open** | Tap center icon, `SEL` footer, or tap-twice on list/grid items | — | `BOOT` (GPIO 61) |
| **Back / Escape** | Tap top-right `[ x ]` (lists) or top-right zone | Short tap `HOME` | Short press `POWER` |
| **Full E-Paper De-Ghost Refresh** | — | Long hold `HOME` (~600 ms) | — |
| **Clean Power Off** | Config → Power Off | — | Hold `POWER` (~2.5 s) |

---

## Built-In Hardware Safety Guarantees

- **Frontlight hardware protection:** `BOARD_FRONTLIGHT_MAX_OUTPUT_PERCENT = 10` is enforced with a `static_assert` and runtime clamp (`duty <= 102/1023`), protecting the YX6016N LED driver from over-current damage.
- **Non-destructive microSD storage:** `BRUCE_SD_DATA_DIR = "/.Bruce"` keeps Bruce config files and self-tests inside `/.Bruce/` with `format_if_mount_failed = false`, leaving existing user files on the SD card untouched.
- **BQ27220 I2C protection:** I2C scanning uses address-probe-only transactions (no blind register reads) with 10 ms clock-stretch tolerance on shared I2C1 (`GPIO 0 / 1`).
- **System I2C pin guard:** `iButton`, `IR`, `RF`, and `buzzer` pins default to `GPIO_NUM_NC` (`-1`), and `setup_ibutton()` rejects unset or `sys_i2c`-conflicting pins so `OneWire` can never steal `GPIO 0` (`I2C1 SDA`).
- **USB stability:** `ANA_SW` (`GPIO 36`) is driven HIGH at boot to keep USB-Serial/JTAG active; `TCA9555 P1.4` (`BT_PA_PWR`) stays HIGH for TPS65185 power rail stability; `MOTOR` and `PA_EN` remain LOW by default.

---

## Quick Start: Backup, Build & Flash

### Prerequisites

- Python 3.10–3.12 with PlatformIO (`pip install platformio esptool pyserial`)
- USB-C cable connected to the Metalio E-Ink4-Plus (enumerates as Espressif USB-Serial/JTAG, `VID:PID = 303A:1001`)

### 1. Back Up Stock 16 MB Flash (Recommended)

Before flashing for the first time, save a full verified backup of your stock firmware:

```sh
python tools/metalio_eink4_plus/backup_stock_flash.py --port COM5
```

To restore your stock firmware at any time:

```sh
python -m esptool --chip esp32s31 --port COM5 --baud 921600 write-flash 0x0 backups/metalio_stock_<timestamp>.bin
```

### 2. Build Bruce Firmware

```sh
pio run -e metalio-e-ink4-plus
```

This builds both the app image (`.pio/build/metalio-e-ink4-plus/firmware.bin`) and a merged single-file image (`Bruce-metalio-e-ink4-plus.bin`).

### 3. Flash to Device

**First-time full flash (merged bootloader + partitions + firmware at `0x0`):**

```sh
python -m esptool --chip esp32s31 --port COM5 --baud 921600 --before default-reset --after hard-reset \
  write-flash -z --flash-mode dio --flash-freq 80m --flash-size 16MB 0x0 Bruce-metalio-e-ink4-plus.bin
```

**Fast incremental app-only update (at `0x10000`):**

```sh
python -m esptool --chip esp32s31 --port COM5 --baud 921600 --before default-reset --after hard-reset \
  write-flash -z --flash-mode dio --flash-freq 80m --flash-size 16MB 0x10000 .pio/build/metalio-e-ink4-plus/firmware.bin
```

*(If auto-reset doesn't enter download mode, hold `BOOT` while plugging in USB or resetting.)*

---

## Hardware-in-the-Loop (HIL) Test Suite

Run the 13-check automated verification suite over USB serial:

```sh
python tools/metalio_eink4_plus/test_device.py --port COM5
```

Add `--interactive` to walk through live visual, frontlight, touchscreen, bezel-key, and physical-button checks:

```sh
python tools/metalio_eink4_plus/test_device.py --port COM5 --interactive
```

### What the Automated Suite Verifies (13 Checks)

1. `boot_no_crash` — Zero panics, exceptions, or watchdog resets during boot
2. `chip_and_memory` — ESP32-S31 @ 320 MHz, 16 MB Flash, 16 MB PSRAM, healthy internal heap
3. `bruce_cli_info` — Bruce serial CLI responsiveness (`info` reports `Metalio E-Ink4-Plus`)
4. `i2c_bus_devices` — Safe probe-only I2C1 scan (`0x19`, `0x20`, `0x38`, `0x51`, `0x55`, `0x68`, `0x6B`)
5. `epd_pattern_refresh` — Full 16-gray + corner-marker EPDiy GC16 refresh (`TPS65185` / `SY7636A` `PWR_GOOD`, `err=0`)
6. `frontlight_pwm_cap` — Frontlight ramp `0 → 50 → 100 → 0%` verifying duty `≤ 102/1023`
7. `touch_ft6336u_probe` — FT6336U chip ID (`0x64`), firmware rev, `G_MODE = 0`, live `touch_feed` samples with `0` I2C errors
8. `battery_and_charger` — BQ27220 voltage/current/SoC and CX25601N charger status
9. `rtc_pcf8563_tick` — PCF8563 RTC seconds advancing across a 2-second interval
10. `storage_sdmmc_and_littlefs` — Non-destructive microSD R/W strictly in `/.Bruce/selftest/rw_check.txt` + LittleFS mount
11. `wifi_sta_scan` — Live Wi-Fi AP scan
12. `ble_nimble_adv` — NimBLE initialization + advertising immediately after Wi-Fi scan (coexistence verification)
13. `post_suite_stability` — Zero crashes across the entire transcript, followed by restoring the Bruce Main Menu

### On-Device Diagnostic CLI (`metalio_diag`)

Connect over USB serial at `115200` baud to run live diagnostics:

```text
metalio_diag status                  # Full JSON hardware telemetry snapshot
metalio_diag epd_pattern             # Draw 16-gray diagnostic pattern + corner markers
metalio_diag epd_clear               # Force full GC16 de-ghost refresh
metalio_diag vcom <1000..2200>       # Live VCOM ink-darkness tuning (default: 1600 mV)
metalio_diag frontlight <0..100>     # Set frontlight % (hardware-capped at <=10% PWM)
metalio_diag touch_read              # Live FT6336U registers, IRQ count, and last coords
metalio_diag input_mon <0|1>         # Stream live touch, bezel, and physical button events
metalio_diag sd_test                 # Non-destructive R/W test inside /.Bruce/selftest/
metalio_diag wifi_scan               # Run Wi-Fi STA scan
metalio_diag ble_test                # Run NimBLE init + advertising test
```

---

## Port Architecture & Key Files

- **[boards/metalio-e-ink4-plus/connections.md](boards/metalio-e-ink4-plus/connections.md)** — Full Rev V1.4 GPIO/I2C/TCA9555 pinout and control mapping
- **[boards/metalio-e-ink4-plus/metalio-e-ink4-plus.ini](boards/metalio-e-ink4-plus/metalio-e-ink4-plus.ini)** — PlatformIO environment (`pioarduino` ESP32-S31 platform, `qio_opi`, 16 MB custom partition table, `USE_EPDIY=1`, `HAS_TOUCH=1`, `USE_SD_MMC=1`, `SD_MMC_4BIT=1`)
- **[boards/metalio-e-ink4-plus/epdiy_display.cpp](boards/metalio-e-ink4-plus/epdiy_display.cpp)** & **[boards/metalio-e-ink4-plus/epdiy/](boards/metalio-e-ink4-plus/epdiy/)** — PSRAM-backed `Adafruit_GFX` canvas (608×342) driving the 1216×684 parallel EPD at native 20 MHz / 85 Hz with 2× row-doubling, fast RISC-V LUT packing, dark-ink UI tone mapping, and non-blocking dirty-rect flushes
- **[boards/metalio-e-ink4-plus/interface.cpp](boards/metalio-e-ink4-plus/interface.cpp)** — Unified `shared_i2c_bus` `TwoWire` adapter (`MetalioSysWireAdapter`), FT6336U ISR + PSRAM `touch_feed` driver, TCA9555 keys, frontlight PWM ceiling, BQ27220/CX25601N telemetry, clean power-off, and `metalio_diag` CLI
- **[boards/metalio-e-ink4-plus/compat_idf6_nimble_adv.c](boards/metalio-e-ink4-plus/compat_idf6_nimble_adv.c)** & **[boards/metalio-e-ink4-plus/link_wraps.py](boards/metalio-e-ink4-plus/link_wraps.py)** — Link-time wrappers adapting ESP-IDF 6.x NimBLE extended advertising (`legacy_pdu=1`) and routing NimBLE heap allocations to PSRAM for stable Wi-Fi + BLE coexistence
- **[boards/_jsonfiles/esp32s31.json](boards/_jsonfiles/esp32s31.json)** — ESP32-S31 PlatformIO board definition and `pins_arduino.h` target support

---

## Upstream Bruce Firmware & Acknowledgements

This repository is a port of **[BruceDevices/firmware](https://github.com/BruceDevices/firmware)** — full documentation for Bruce's Wi-Fi, BLE, WebUI, Files, Scripts, and Clock features is available on the [Bruce Wiki](https://wiki.bruce.computer/) and [Bruce Discord](https://discord.gg/WJ9XF9czVT).

- **Upstream Bruce Firmware:** [BruceDevices/firmware](https://github.com/BruceDevices/firmware) (`@pr3y`, `@bmorcelli`, `@IncursioHack`, `@Luidiblu`, `@eadmaster`, `@rennancockles`, `@7h30th3r0n3`, `@Tawank`, `@geo-tp`, and contributors)
- **Metalio E-Ink4-Plus Hardware Reference & EPDiy Adaptation:** [CloudZao/Metalio-E-INK4-Plus](https://github.com/CloudZao/Metalio-E-INK4-Plus)
- **EPDiy E-Paper Driver:** [vroland/epdiy](https://github.com/vroland/epdiy)
