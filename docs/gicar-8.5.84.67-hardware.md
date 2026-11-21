# Gicar `8.5.84.67` (`DOS. 3d5 DELUXE BI-POWER`) Hardware Reference

Hardware analysis of a 2007 **La Marzocco GS3 AV** main control board ([IMG_1367.jpg](../photos/IMG_1367.jpg), [IMG_1369.jpg](../photos/IMG_1369.jpg), [IMG_1386.jpg](../photos/IMG_1386.jpg), [IMG_1387.jpg](../photos/IMG_1387.jpg)).

---

## Identification

| Attribute | Observed Value |
|-----------|----------------|
| **Manufacturer / Silkscreen** | Gicar `DOS. 3d5 DELUXE` / `2PTK BI-POWER` (`3d5` = 3-group, Dosatori, 5-function; `2PTK` = 2× PT1000 RTD inputs `PTV`/`PTC`) |
| **PCB Code** | `8.5.84.67` (`TYPE1 15-66`) |
| **Firmware Sticker (44-pin QFP)** | `3D5LUFAM` (`22/05/07`) — La Marzocco GS3 AV, **Atmel AVR core**, pre-2015 (prior to TB-105 `3d5LuFam_116`); stock brew/autofill safety timer = 50 s (120 s in `3d5LUFAM120_116`) |
| **Relay Date Code** | `05/06` on `RL7`; `RL1` is Schrack `RT314012` (12 VDC coil, 16 A / 250 VAC) |
| **External Memory** | 8-pin SOIC serial EEPROM immediately adjacent to the 44-pin QFP MCU |
| **Shift Registers** | 2× `74HC595` SMD shift registers on the underside |
| **Voltage Jumpers (`CN13`)** | Pins 1–2 and 3–4 jumpered (`115 VAC`); `230 VAC` = single jumper on pins 2–3 |
| **Reference Schematic** | Gicar `SCHEMA DI COLLEGAMENTO x 3d5 DELUXE BI-POWER` (`COD. 9.5.25.60S`) |

---

## Connector Map (`COD. 9.5.25.60S`)

| Connector | Location (Top Side) | Function |
|-----------|---------------------|----------|
| **`CN1` / `CN5`** | Top-left (`PTV` / `PTC`, next to blue trimpots) | Coffee boiler & steam boiler **PT1000 RTD** temperature probes *(directly compatible with APEC `apec-carrier-lm-gs3`)* |
| **`CN2`** | Left ribbon header (`1GR`) | Group 1 keypad (buttons + LEDs) |
| **`CN3`** | Bottom-left green terminal block | Boiler water level probe (`SLiv`), water tank level probe (`STank`), `FLOW METER 1` (`+`, `-`, `OUT1`), ground |
| **`CN8`** | Bottom-left 4-pin header (`RS232`) | Serial transmission port — **active by default**; per `9.5.25.60S`, inserting a jumper across pins 2–3 **disables** serial transmission |
| **`CN9`** | Center 2×5 (10-pin) shrouded header (`OBP`) | `micro programming` (On-Board Programming) |
| **`CN10`** | Bottom-center 2×7 (14-pin) header (`DISPLAY`) | LCD connecting cable — drives a standard **16×2 HD44780-style character LCD** |
| **`CN12`** | Bottom-right 2-pin header (`SSRV`) | Steam boiler Solid State Relay (`+` / `-` DC control) |
| **Top Fastons** | Top-center (4 vertical spade terminals below `TR1`) | Coffee boiler Solid State Relay (`+` / `-` DC control) |
| **`CN13`** | Top-right 4-pin green terminal block | `SUPPLY SELECTION` (`115 VAC` = 1–2 & 3–4; `230 VAC` = 2–3) |
| **`CN14`** | Right long green terminal block (`ALIM. E ATTUATORI`) | Mains `SUPPLY 50/60 Hz` (via `F1` glass fuse) + `LOADINGS COMMON` AC outputs (`PUMP`, `GROUP 1 SOL. VALVE`, `FILLINGUP SOL. VALVE`, `TEA SOL. VALVE`, `ON/OFF`) |

---

## Dumping & Probing Notes

* **External 8-pin SOIC EEPROM:** Not read-protected. Can be read non-destructively with a SOIC-8 test clip + CH341A/TL866 while holding the MCU in reset (stores user settings, counters, and calibration).
* **Main MCU (`CN9 OBP`):** Atmel AVR 44-pin TQFP core (classic 10-pin `2×5` ISP/JTAG header). Verify the exact `ATmega` part number under the `3D5LUFAM` sticker and beep out `VCC`/`GND`/`RESET`/`MOSI`/`MISO`/`SCK` on `CN9` before attaching a **USBasp** (read-only: `avrdude -c usbasp -p <part> -n`, then `-U flash:r:...:r`; **never** pass `-e` or unlock fuses).
* **No Spare Board Power:** Do not tap the Gicar board's 5 V / 12 V rail to power external microcontrollers (ESP32/UNO Q)—always use a separate 5 V supply.
* **Serial Sniffing (`CN8 RS232`):** Measure idle pin voltages relative to logic `GND` first (5 V TTL vs. ±12 V RS-232) and check for inverted UART polarity (`9600 8N1` is standard on Gicar; see [marax-v112-stm8-re.md](marax-v112-stm8-re.md)).
* **⚠️ Mains Safety:** `CN13`, `CN14`, `F1`, `RL1`–`RL7`, and the heavy tin-plated traces on the underside carry live mains AC. Power only the low-voltage DC rail on the bench—or use a USB isolator (`ADuM3160`)—when attaching a logic analyzer or programmer.
