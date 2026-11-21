# La Marzocco GS3 — Gicar `8.5.84.67` Hardware & Reverse-Engineering Toolkit

Hardware reference, high-resolution PCB photography, Gicar STM8 firmware reverse-engineering notes, and non-destructive control-mod designs for early/pre-2015 **La Marzocco GS3 AV** machines equipped with the **Gicar `DOS. 3d5 DELUXE BI-POWER`** (`8.5.84.67` / `3D5LUFAM`) controller board.

> **⚠️ Safety Warning:** Espresso machine controllers switch live mains AC (115–230 VAC) next to pressurized steam and boiling water. Always disconnect mains power before probing or wiring, use a USB isolator for bench captures, and never bypass hardware thermal cutouts or pressure relief valves.

---

## Contents

| Path | Description |
|------|-------------|
| [docs/gicar-8.5.84.67-hardware.md](docs/gicar-8.5.84.67-hardware.md) | Board identification (`8.5.84.67` / `3D5LUFAM`), full `9.5.25.60S` connector map (`CN1`–`CN14`), `CN8` serial jumper & `CN10` 16×2 HD44780 LCD notes, bench-testing notes, and curated external links |
| [docs/marax-v112-stm8-re.md](docs/marax-v112-stm8-re.md) | Complete address-verified reverse-engineering report of a Gicar `STM8S003F3P` firmware (`MaraX V112`, 8 KB flash) as a reusable Gicar firmware reference (init walker, 877-word NTC table, shift-register output bytes, `9600 8N1` UART spec, EEPROM `0x55` schema) |
| [docs/ssr-ramp-interposer.md](docs/ssr-ramp-interposer.md) | Non-destructive, low-voltage DC SSR interposer design (`CN12` + Coffee SSR Fastons) for `dT/dt` ultra-slow warm-up and cooldown without modifying stock Gicar firmware or touching mains AC |
| [photos/](photos/) | High-resolution front, back, and close-up photos of an original 2007 GS3 AV `8.5.84.67` (`3D5LUFAM 22/05/07`) board |

---

## Board Quick Reference (`8.5.84.67`)

![Top side of Gicar DOS. 3d5 DELUXE BI-POWER](photos/IMG_1386.jpg)

![Bottom side of Gicar 8.5.84.67 with 3D5LUFAM MCU](photos/IMG_1387.jpg)

---

## Related Open-Source Espresso Projects

- **Variegated Coffee APEC (Open-Source GS3 Drop-In Replacement):**
  - [apec-carrier-lm-gs3](https://github.com/variegated-coffee/apec-carrier-lm-gs3) — 6-layer GS3 carrier board
  - [apec-som](https://github.com/variegated-coffee/apec-som) — `RP2350B` + `ESP32-C6` + 24-bit `ADS124S08` / `FDC1004` SoM
  - [apec-lm-gs3-hmi-module](https://github.com/variegated-coffee/apec-lm-gs3-hmi-module) — 2.79" IPS TFT + 6 RGB tactile buttons in the stock GS3 display housing
  - [variegated-rs](https://github.com/variegated-coffee/variegated-rs) — Rust / Embassy firmware
- **Gicar Serial & Telemetry Projects:**
  - [antondlr/gicar-serial](https://github.com/antondlr/gicar-serial) — Gicar RS-232/UART protocol tooling & ESPHome bridge
  - [Sc00bs110/linea-mini-controller](https://github.com/Sc00bs110/linea-mini-controller) — Local ESP32-S3 controller over native La Marzocco/Gicar serial
  - [michelhe/pimp-my-marax](https://github.com/michelhe/pimp-my-marax) & [bancbanus/marax_monitor](https://github.com/bancbanus/marax_monitor) — Gicar UART telemetry monitors
  - [m1n1.de — Lelit MaraX V2 Gicar Internals](https://www.m1n1.de/lelit-mara-x-v2-gicar-internals/) — Gicar STM8 dump, pinouts, and V112 serial patch

---

## License & Provenance

All original photography, hardware documentation, and reverse-engineering analysis in this repository are original work. External Gicar wiring diagrams, La Marzocco service bulletins, and third-party firmware binaries are referenced by link/citation only and are not redistributed here.
