# Non-Destructive Low-Voltage SSR Interposer (`dT/dt` Slow Warm-Up & Cooldown)

Design notes for adding **rate-limited warm-up and gentle cooldown** (to minimize thermal expansion stress on boiler seals/fittings and cap peak wattage) to a stock La Marzocco GS3 AV **without** modifying Gicar firmware, replacing the main board, or touching mains AC wiring.

---

## Why This Works

Stock Gicar `3D5LUFAM` firmware (and even La Marzocco's modern IoT retrofit) only supports a fixed target setpoint, driving full PID duty cycle from cold start to 93 °C / 125 °C and cutting power abruptly on shutdown.

Because the GS3 uses **external Solid State Relays (SSRs)** driven by low-voltage DC control lines from the Gicar board, an external microcontroller (e.g., an ESP32) can sit inline on **just those two DC control cables** and act as a **duty-cycle / `dT/dt` gate**:

1. **Coffee Boiler SSR:** 4 vertical Faston spade terminals (top-center, below `TR1` in [IMG_1386.jpg](../photos/IMG_1386.jpg)).
2. **Steam Boiler SSR:** 2-pin `CN12` / `SSRV` header (bottom-right, next to `CN10 DISPLAY` in [IMG_1386.jpg](../photos/IMG_1386.jpg)).
3. *(Optional)* **Temperature Feedback:** Passive tap on `CN8 RS232` serial telemetry (or high-impedance ADC tap on `CN1`/`CN5`) for closed-loop `dT/dt` control.

---

## Architecture & Fail-Safe Properties

```text
Gicar SSR+ / SSR-  ──►  [Optocoupler Sense] ──► ESP32 Gate Logic
                   ──►  [Series MOSFET / Opto-SSR] ──► Stock GS3 Boiler SSR
```

- **Fail-safe by construction:** The interposer can only **reduce or block** the Gicar's SSR drive—it can **never** energize a heater unless the stock Gicar board is *also* commanding heat.
- **All stock safety interlocks remain active:** Boiler water-level (`SLiv`) dry-run cutoff, Gicar max-temperature limits, and physical high-limit thermal cutouts are completely untouched.
- **Stock display stays accurate:** Unlike NTC spoofing, the front-panel LCD continues displaying true boiler temperatures.
- **Zero EEPROM wear & 100% reversible:** Built with male-to-female pigtails (`CN12` + 1/4" Faston jumpers), unplugging it restores the factory harness in seconds.

---

## Operating Modes

- **Slow Warm-Up (`dT/dt` cap):** During cold start, gate the Gicar's SSR pass-through to a low max duty cycle (e.g., 15–30%, or dynamically adjusted to hold `1–2 °C/min`), transitioning to 100% pass-through once near setpoint.
- **Slow Cooldown:** Before shutting down, keep the Gicar powered on while the interposer linearly tapers max allowed SSR duty cycle down to 0% over 60–90 minutes, then holds SSR pass-through OFF.
