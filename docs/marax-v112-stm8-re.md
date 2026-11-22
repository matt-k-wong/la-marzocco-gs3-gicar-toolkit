# Gicar STM8 Firmware Reverse-Engineering Report (`Mara_Flash_112_serial_standby_wake_TEST_v1.bin`)

- **Target:** `sources/gicar_fw/MaraX_112_Patched_Firmware/Mara_Flash_112_serial_standby_wake_TEST_v1.bin` (8,192 bytes, `0x8000`–`0x9FFF`)
- **Reference Notes:** `sources/gicar_fw/MaraX_112_Patched_Firmware/README_TEST.txt`
- **SHA-256 (patched):** `69b691a43e47f76c9153a892b7c24eeb88f4e1888d71e821ce3e80f437f90ab1`
- **SHA-256 (original V112):** `78126b253706b6af92caab55043b15526bd0cd9018685e2a67810e3e7820d1c8`
- **MCU / Clock / UART:** STMicroelectronics `STM8S003F3P`, `fMASTER = fCPU = 8 MHz` (`HSIDIV = /2`), `UART1` `9600 8N1` (no parity)
- **Disassembly Method:** `radare2 6.2.6` (`gmtdisas` STM8 decoder) via `r2pipe` per-instruction `pdj 1` queries (`/tmp/gicar/listing3.txt`, `/tmp/gicar/analysis3.json`)

---

## 1. Annotated Memory & Vector Map

### Flash & RAM Regions

| Address Range | Region | Purpose |
|---------------|--------|---------|
| `0x8000–0x807F` | Vector Table | 32× 4-byte `82 00 <addr>` jump slots (`RESET` + 3 active IRQs + trap stubs) |
| `0x8080–0x80D7` | Patched Mailbox | `0x8080` serial command dispatcher (replaces 44 original zero words) |
| `0x80D8–0x87B1` | NTC Lookup Table | 877 big-endian 16-bit words (`10`→`1550`, i.e., `1.0 °C`–`155.0 °C` in `0.1 °C` units) |
| `0x87B2–0x9E13` | Firmware Code & FP/Control | Main loop (`0x9B3C`), state handlers (`0..4`), FP/expression helpers (`0x9103–0x9226`, `0x9583`), UART, ADC, EEPROM, shift driver |
| `0x9E14–0x9E25` | C Init Table | Zero-fill (`0x9E85`: `0xB9` bytes at `0x1A–0xD2`) and copy (`0x9D57`: `10` bytes `0x9FE4`→`0x10–0x19`) |
| `0x9E26–0x9FE3` | ISRs & Init/Trap | TIM1 ISR (`0x9E26`), RESET (`0x9EF9`), trap stub (`0x9FD6`→`0x9FDF`), init walker (`0x9EA3`) |
| `0x9FE4–0x9FED` | ROM Defaults | `03A2 0078 044C 0500 04EC` copied to `0x10–0x19`: `[0x10]=0x03A2` (`93.0 °C`), `[0x12]=0x0078` (`120`, a timer count read at `0x8CF4`/`0x8F79`; **not** `12.0 °C`), `[0x14]=0x044C` (`110.0`), `[0x16]=0x0500` (`128.0`), `[0x18]=0x04EC` (`126.0`) |
| `0x4000–0x4001` | Internal EEPROM | `0x4000` = auto-standby flag (`B6`), `0x4001` = `0x55` init magic |
| `0x0000–0x03FF` | RAM & Stack | `0x00–0x0F` FP/scratch, `0x10–0x19` defaults, `0x1A–0xD2` zero-init state/UART/timers, `SP` init `0x03FF` |

### Vector Table (`0x8000–0x807F`)

> **Slot convention:** the table is 32 four-byte slots at `0x8000 + 4n`; slot `0` is `RESET`, slot `1` is `TRAP`, and IRQ `k` occupies slot `k + 2` (`0x8008 + 4k`). The populated handler slots are therefore IRQ `11` (`TIM1` update, `0x8034`), IRQ `18` (`UART1` RX, `0x8050`), and IRQ `22` (`ADC1`, `0x8060`); slot `19` (`0x804C`) is IRQ `17` (`UART1` TX) and contains the trap stub, consistent with TX being polled in `0x9300` rather than interrupt-driven. Handler identity is additionally proven by the peripheral registers each stub touches.

| Slot | Address | Target | Verified Register Accesses | Function |
|------|---------|--------|--------------------------|----------|
| `0` | `0x8000` | `0x9EF9` | `SP ← 0x03FF`, `0x9FD9`, `0x9EA3`, `0x9B27` | `RESET` |
| `13` | `0x8034` | `0x9E26` | Clears `TIM1_SR1` `UIF` (`0x5255` bit 0) | `TIM1` Update ISR (~`1.000 ms`) |
| `19` | `0x804C` | `0x9FD6` | None (trap) | `UART1` TX vector — unused; TX is polled |
| `20` | `0x8050` | `0x9D2A` | Reads `UART1_SR` (`0x5230`) then `UART1_DR` (`0x5231`) | `UART1` RX ISR (patched decoder) |
| `24` | `0x8060` | `0x9CFD` | Reads `ADC_DRL` (`0x5405`), `ADC_CSR` (`0x5400`) | `ADC1` EOC ISR |
| All others | — | `0x9FD6` | Jumps to `0x9FDF` | Unused / Trap stub |

---

## 2. Pin & Peripheral Function Table

| Peripheral | Verified Addresses | Configuration / Behavior |
|------------|--------------------|--------------------------|
| **CLK** | `CLK_CKDIVR` (`0x50C6`), `CLK_ICKR` (`0x50C0`), `CLK_PCKENR1` (`0x50C7`) | `0x9698` sets `CLK_CKDIVR = (A & 0xE7) \| 0x08` (`HSIDIV = /2` → `8 MHz`) and waits `CLK_ICKR` bit 1; the only `PCKENR1` write in the image is `bset [0x50C7], 7` at `0x9DB0` (`TIM1`) |
| **WDT** | `0x50E0–0x50E2` | Serviced with `mov [0x50E0], 0xAA` in main loop (`0x9B3C`) and inside EEPROM/shift loops |
| **TIM1** | `0x5250` base (`CR1` `0x5250`, `IER` `0x5254`, `SR1` `0x5255`, `ARRH/L` `0x5262/0x5263`) | `0x9DA6`: dummy read/write of `CR1`, `IER` bit 0 (`UIE`), `ARR = 0x1F40` (`8000`), `CR1` `CEN`; `PSCR` is never written (reset value `0`) → `1.000 ms` tick; `0x9E26` divides by `9` (`0xD0`) → `0xCD` (~`9 ms`) |
| **UART1** | `SR` `0x5230`, `DR` `0x5231`, `BRR1` `0x5232`, `BRR2` `0x5233`, `CR1–3` `0x5234–0x5236` | `0x9BE5` computes `8,000,000 / 9,600 = 833` (`0x0341`) → `BRR1 = 0x34`, `BRR2 = 0x01` (`9603.8` baud, `0.04%` err), `8N1`, `CR2` `TEN\|REN` (`0x0C`); `RIEN` (bit 5) set only in `0x9300`'s default state |
| **GPIOA** | `0x5000–0x5004` (`ODR,IDR,DDR,CR1,CR2`) | `0x9649`: `PA1, PA2, PA3` outputs (`0x0E`); `PA1` = shift data, `PA3` = shift clock, `PA2` = latch (`0x9AE5`) |
| **GPIOB** | `0x5005–0x5009` | `0x9649`: `PB3, PB4` static outputs high (`0x18`) |
| **GPIOC** | `0x500A–0x500E` | `0x9649`: `PC7` output (`0x80`), cleared only when a shift frame is latched; `0x96BD` samples `PC6` low-active (inverted) and `PC3`/`PC5` high-active |
| **GPIOD** | `0x500F–0x5013` | `0x9649`: `PD5` output (`0x20`); `0x96BD` samples `PD1` low-active and `PD4` high-active; the `D3` path in `0x8080` requires `PD1` **high** (`btjf [0x5010],1`) |
| **ADC1** | `CSR` `0x5400`, `CR1` `0x5401`, `CR2` `0x5402`, `DRH/L` `0x5404/0x5405` | `0x9B68` cycles `AD = 0..2` → channels `2, 3, 4` (`(AD+2)&0x0F`); `0x9CFD` captures; `0x98CC` + `0x9746` convert |
| **CFG_GCR** | `0x7F60` | `0x9649` executes `bset [0x7F60], 0` → `SWD` bit set, disabling the SWIM debug pin |
| **ITC_SPR3** | `0x7F72` | `0x9DA6`: `(old & 0x3F) \| 0x40` → bits `7:6 = 01`, `TIM1` ITC priority level 1 |
| **EEPROM** | `0x4000+` | `0x9C21` block write (`Y + 0x4000`, WDT per byte), preceded by `0x9F65` `FLASH_DUKR` (`0x5064`) unlock (`0xAE`, `0x56`); `0x9D7F` block read; `0x9FC2` writes `B6` → `0x4000` |

### Debounced Input Counters (`0x96BD`)

`0x96BD` is called from the main loop after the ADC/temperature services. Each channel is an 8-bit up/down counter that saturates at `0x32` (`50`). There is no fixed time base inside the routine; one increment/decrement occurs per main-loop pass. Counter `0x78` additionally clamps a down-count through `0x19` to `0x18`.

| RAM counter | Sampled pin | Increment condition | Decrement / clear condition | Use (verified) |
|-------------|-------------|---------------------|-----------------------------|----------------|
| `0x7C` | `PC6` (`0x500B` bit 6, inverted) | `PC6` low | `PC6` high (decrement) | Compared with `0x19` by `0x99BD`; selects fill/steam state (`B8`/`B9`) |
| `0x78` | `PD1` (`0x5010` bit 1) | `PD1` low | `PD1` high (decrement; `0x19`→`0x18`) | Wake/standby timer: `0x8F1B` requires `< 0x19`; mailbox requires `< 0x19`; State 0 boots at `< 0x1A` |
| `0x79` | `PC3` (`0x500B` bit 3) | `PC3` high | `PC3` low (`clr`) | `0x9F3A` returns 1 when `>= 0x19` → telemetry mode byte `'C'` instead of `'+'` |
| `0x7A` | `PD4` (`0x5010` bit 4) | `PD4` high | `PD4` low (`clr`) | `>= 0x19` selects coffee setpoint `0x0398` in `0x8C22` |
| `0x7B` | `PC5` (`0x500B` bit 5) | `PC5` high | `PC5` low (`clr`) | `>= 0x19` selects coffee setpoint `0x03C0` in `0x8C2D` |

After the counters, `0x9732` sets `AE` bit 6, copies `AF`→`0xB1` and `AE`→`0xB0`, and calls `0x9EBA` only when `BC == 0`.

### Output Shift Register (`0x9AE5` / `0x9EBA`) & `AE` / `AF` Bit Assignments

> **Schematic verification:** Cross-referenced against the public MaraX V2 control-board schematic (`m1n1.de`, `Lelit_MaraX_V2_Schema_Seite_1.png`, Sheet `1/2`). `U1` (`STM8S003F3P`) drives two daisy-chained `TPIC6C595N` open-drain shift registers: `PA1` → `U2` `SER_IN` (pin 2), `U2` `SER_OUT` (pin 9) → `U3` `SER_IN` (pin 2); `PA3` → `SRCK` (pin 15), `PA2` → `RCK` (pin 10), and `PC7` → active-low `G` (Output Enable, pin 8) on both ICs. Because `0x9EBA` shifts `0xB1` (`AF`) first and `0xB0` (`AE`) second (MSB-first), **`AF` lands in `U3` (far register)** and **`AE` stays in `U2` (near register)**. Sheet `2/2` (the HV relay board connected via `JP1`/`JP2`) is not published, so loads beyond `JP2` pins 2–5 remain inferred from firmware context.

| Byte / Bit | Shift-Register Pin | Schematic-Verified Net (`Schema_Seite_1.png`) | Verified Writers / Readers & Function |
|------------|--------------------|-----------------------------------------------|---------------------------------------|
| `AE` bit `0` | `U2` `DRAIN0` (pin 3) | `R9` (`470 Ω`) → `CN6` pin `a1` (**LED drain**) | `0x8EF5`/`0x8F0D`, `0x9F1C` (`BB < 4`), `0x94D1` — front-panel LED (blinks/lights during heat/ready, cleared in standby) |
| `AE` bit `1` | `U2` `DRAIN1` (pin 4) | `R8` (`470 Ω`) → `CN6` pin `a2` (**LED drain**) | `0x9A0E`/`0x9A1E` (gated by `0x9FB0`/`B6`) — front-panel LED (standby/status) |
| `AE` bit `2` | `U2` `DRAIN2` (pin 5) | `R7` (`470 Ω`) → `CN6` pin `a3` (**LED drain**, labeled *"a3 is the drain for LED"*) | `0x8E78`/`0x8EAC`, `0x940C`/`0x9411`, `0x9437`, `0x995E`/`0x9966` — front-panel LED (mode/status) |
| `AE` bit `3` | `U2` `DRAIN3` (pin 6) | `CN9` pin 2 (**Buzzer**, pin 1 = `+12V`) | `0x9464`/`0x9477`/`0x947D` (State 2 `B2`/`CA` countdown) — fault/alert buzzer |
| `AE` bit `4` | `U2` `DRAIN4` (pin 11) | `JP2` pin 4 (**HV board connector**; Sheet 2/2 load unverified) | `0x9AA3`/`0x9AC6`/`0x9ACB`/`0x9AE0` (`0x9A85`), read at `0x9C5C`, `0x9EDA` — boiler-fill phase output *(fill solenoid/pump inferred)* |
| `AE` bit `5` | `U2` `DRAIN5` (pin 12) | `JP2` pin 5 (**HV board connector**) | Unwritten in firmware |
| `AE` bit `6` | `U2` `DRAIN6` (pin 13) | `R5` → `Q2` (`2N7002`) gate (sensor/probe bias network) | `0x9732` (`bset [0x00ae], 6` in `0x96BD`) — unconditional per-scan enable |
| `AF` bit `0` | `U3` `DRAIN0` (pin 3) | `CN5` pin 2 (**`Solid State Relay Heizung`**) | `0x8CA2`/`0x8CAE`, `0x8D11`/`0x8D17`, `0x8D65`/`0x8DA7`, `0x8DDC`/`0x8DE2`; read at `0x9385` — **sole boiler heater SSR**, also reported in UART telemetry |
| `AF` bit `4` | `U3` `DRAIN4` (pin 11) | `JP2` pin 2 (**HV board connector**; Sheet 2/2 load unverified) | `0x9C88`/`0x9C8D` (`0x9C5C` condition tree, `B3 >= 3`) — HV-board output *(pump/solenoid enable inferred)* |
| `AF` bit `5` | `U3` `DRAIN5` (pin 12) | `JP2` pin 3 (**HV board connector**; Sheet 2/2 load unverified) | `0x8F31`, `0x8F94`/`0x8F9A` (`BF != 0` during lever pull) — brew/lever-active HV-board output *(pump/brew relay inferred)* |

---

## 3. State Machine (`RAM 0xB3`)

```mermaid
stateDiagram-v2
    [*] --> S0 : RESET 0x9EF9 -> 0x9EA3 -> 0x9B27, B3=0
    S0 : B3=0 - 0x97CA boot / EEPROM
    S1 : B3=1 - 0x93FD AE2 / AE0-2 only
    S2 : B3=2 - 0x942B fault display
    S3 : B3=3 - 0x9949 fill / preheat
    S4 : B3=4 - 0x8E5D thermal control

    S0 --> S3 : 0x78 below 0x1A -> 0x9E66
    S0 --> S1 : 0x78 at least 0x1A and C7=0 -> B3=1
    S2 --> S3 : 0x9F0C=1 and (0x99 & 0x0E)=0 -> 0x9E66
    S3 --> S3 : B4=0 fill (0x9A85 / 0x9F2C)
    S3 --> S2 : 0x9A85 timeout or 0x99BD
    S3 --> S4 : B4=1 and 0x9ECF=1 -> B3=4, AB=0x0708
    S4 --> S2 : 0x99BD, 0x7C at least 0x19, B8=0x0A, B9=0, BF=0
    S4 --> S2 : 0x9A85 fill timeout
    S4 --> S4 : D3 2C -> AB=1, B3 unchanged
    S4 --> S3 : D7 28 or lever 0x8F50, AB=1 and B6=1 -> B3=3, B4=1

    note right of S1
      0x93FD-0x9425 writes only AE bits.
      No B3 store exists on this path, so
      there is no verified exit in this image.
    end note
    note right of S2
      0x9746 can force B3=2 from any
      non-zero state when
      ([0x66] - 6) is at least 0x0394.
    end note
```

**Verified `B3` transition detail**

| From → To | Setter | Exact condition |
|-----------|--------|-----------------|
| `S0 → S3` | `0x9E66` (`0x9832`) | `[0x78] < 0x1A`; sets `B3=3`, `B4=0`, `B2=0x0B`, `B8=B9=0x14` (because old `B3==0`), and `C6=0x28` when `0x9F3A()==0` |
| `S0 → S1` | `0x981D` | `[0x78] >= 0x1A` and `C7==0`; also toggles `B6` and writes EEPROM `0x4000` |
| `S2 → S3` | `0x9E66` (`0x9450`) | `0x9F0C()==1` (`B8==0`, `0x99` bit 0 clear) and `(0x99 & 0x0E)==0`; `B8=B9=0x0A` |
| `S3 → S4` | `0x998E` | `B4==1`, then `0x9A85`, then `0x9ECF()==1` (`BD==0`, `0x99` bit 1 clear, `AE` bit 4 clear); sets `B3=4`, `B5=(B5 & ~0x20) \| 0x1A`, `0x93=[0x72]`, `AB=0x0708`, `0x97=0x1E`, `A5=0x04B0` if `[0x9B]>=0x01F5` |
| `S3/S4 → S2` | `0x9AD3` (inside `0x9A85`) | Fill timeout: `[0x68]>=0xC3`, `BE==0`, `[0x78]<0x19`, `AE` bit 4 already set, `[0x9F]==0`; also sets `0x99` bit 1 |
| `S4 → S2` | `0x99BD` | `[0x7C]>=0x19`, `B8=0x0A`, `B9==0`; then `BF>=0x5B → BF=0x5A`, else `BF==0 → 0x99` bit 0 set and `B3=2` |
| `S4 → S4` | `0x80B6`–`0x80B8` (`D3` mailbox) | `D3 2C`: `AB=0x0001`; `B3` is not written, so standby is a flag, not a state |
| `S4 → S3` | `0x8F50` / `0x80C1` | `AB==1` and `B6==1` (native lever path also requires `[0x78]==0x19` or `CB==0x16`); sets `B3=3`, `B4=1`. At `0x8F1B`, `[0x78]<0x19` with `CB==0` or `CB==0x17` takes the clear branch at `0x8F2B` (clears `B5.0`, `BF`, `AF.5`), so only `CB==0x16` (or `[0x78]==0x19`) reaches `0x8F40` |

State `1` is therefore a terminal display/hold state in this image: its handler (`0x93FD–0x9425`) manipulates only `AE` bit 2 and `AE` bits 0–2, and no direct or pointer store on that path writes `B3`.

### State-4 Thermal Setpoints

Every state-4 pass rewrites `[0x10]` and `D3`, and the rows below are evaluated in order, so the last row that matches is the one that takes effect. Rows 5–8 are conditioned on `B5` bit 3 and split by `C2`/`C4`; rows 9–11 are the trailing heat-request branch, split by `C4`. Values are in `0.1 °C`.

**Coffee-boiler setpoint `[0x10]` (`0x8C05–0x8C36`)**

| Order | Condition | Value |
|-------|-----------|-------|
| 1 | always at entry | `0x0370` = `88.0` |
| 2 | `0x9FBC()!=0` (`[0x79]>=0x19`) and (`B5` bit 0 or `C3!=0`) | `0x04B0` = `120.0` |
| 3 | else `[0x7A] >= 0x19` | `0x0398` = `92.0` |
| 4 | else `[0x7B] >= 0x19` | `0x03C0` = `96.0` |
| 5 | none of 2–4 | remains `0x0370` = `88.0` |

**Steam-boiler setpoint `D3` (`0x8C0A–0x8D96`)**

| Order | Address | Condition | Value |
|-------|---------|-----------|-------|
| 1 | `0x8C0A` | always at entry | `0x0500` = `128.0` |
| 2 | `0x8C58` | `A5 != 0` | `0x0564` = `138.0`; reloads `AB=0x0708`; sets `B5` bit 2 when `A5 < 3` |
| 3 | `0x8C6F` | `A5 == 0` and `B5` bit 3 set | `0x0500` = `128.0`; reloads `AB=0x0708` |
| 4 | `0x8C8C` | `A5 == 0`, `B5` bit 3 clear, `AB==1`, `B6==1` | `0x0001` (standby sentinel) |
| 5 | `0x8D22` | `B5` bit 3 set, `C2 != 0` | `0x0546` = `135.0`; `C2` cleared once `[0x76] >= [0x10]` |
| 6 | `0x8D3E` | `B5` bit 3 set, `C2 == 0`, `0x9FBC()!=0`, and (`B5` bit 0 or `C3!=0`) | `0x0550` = `136.0` |
| 7 | `0x8D48` | `B5` bit 3 set, `C2 == 0`, no row-6 match, `C4 == 1` | `0x049C` = `118.0` |
| 8 | `0x8D4D` | `B5` bit 3 set, `C2 == 0`, no row-6 match, `C4 != 1` | `[0x16]` (ROM `0x0500` = `128.0`) |
| 9 | `0x8D86` | heat-request branch, `C2 != 0` or (`0x9FBC()!=0` and `B5` bit 0) | `0x0550` = `136.0` |
| 10 | `0x8D90` | no row-9 override, `C4 == 1` | `[0x14]` (ROM `0x044C` = `110.0`) |
| 11 | `0x8D94` | no row-9 override, `C4 != 1` | `[0x18]` (ROM `0x04EC` = `126.0`) |

The hysteresis/comparison literals used around these writes are `0x0438` (`108.0`) and `0x0456` (`111.0`) against `[0x72]`, and `0x0320` (`80.0`) against `[0x76]`. These three literals gate the `B5` bit 5 arming/latch that drives **`AE` bit 0** (`0x8EF5`/`0x8F07`, front-panel LED `CN6 a1`), separate from the **`AF` bit 0** heater SSR (`CN5` pin 2) control path.

### Software-Float Time-Proportional Controller (`0x8DE8` → `0x9583` → `0x94D6` → `RAM 0xC9`)

When `C8 == 0` (`0x8DD4`), State 4 calls `0x8DE8` → `0x9583(temp = float([0x76]), setpoint = float([0x10]), window = 20, band = 50.0)` and stores the returned `0..20` duty count in **`RAM 0xC9`** while reloading `C8 = 20`. Every ~`81 ms` scheduler pass (`0x904D–0x905D`) decrements `C8` and `C9`; `0x8DD8` asserts **`AF` bit 0** (Heater SSR `CN5`) iff `C9 != 0`, giving a time-proportional duty cycle of `C9 / 20` over a ~`1.62 s` window.

- **Coefficient Initialization (`0x97D7–0x97E3` → `0x9CC8`):**
  - `@0x85` (`Kp`): `float(0x0032) / 10.0` (`0x9F45`) = **`5.0`**
  - `@0x89` (`Ki` / `Kff`): `float(0x0005) / 100.0` (`0x8A64` + `0x9F89`) = **`0.05`**
  - `@0x8D` (`Kd`): `float(0x0028) / 10.0` (`0x9F45`) = **`4.0`**
- **Error & Band Check (`0x9583`):**
  - Computes `Δ = setpoint − temp` (in `0.1 °C` units).
  - Big-error test: `5000 / setpoint < |Δ · 100 / setpoint|` ⟺ **`|Δ| > 50` (`5.0 °C`)**.
  - **Big-error branch (`0x9617`):** calls `0x9F5B` (resets PID state); returns **`C9 = 20`** if `Δ >= 0`, else **`C9 = 0`**.
- **Small-Error Control Law (`0x94D6`, called at `0x95DC` with `A = Δ · 100 / 50 = 2Δ`):**
  - Computes `t1 = I + A` (stored at `D+1`), `t2 = Kd · (A − A_prev)`, `t3 = Ki · saved[0x0C]`, and `u = clamp(Kp · A + t3 + t2, 0.0, 100.0)`.
  - Stores `A_prev` at `@0x81` (`0x9534`) and `I = clamp(t1, -100.0, 100.0)` at `@0x7D` (`0x953E–0x955D`; `@0x7D` and `@0x81` have no other xrefs in the image).
  - **Verified semantic anomaly at `0x9512`:** The inline stack-offset byte after `call 0x984B` is `0x05` (`D+5` = `saved [0x0C]` = `setpoint`) rather than `0x01` (`D+1` = `t1 = I + A`). Thus the executed `Ki` term is **`0.05 · setpoint`** (a constant feed-forward offset, ~`44` at `88.0 °C`) while the clamped integrator `@0x7D` is updated but never fed into `u`.
- **Duty-Count Quantization (`0x9583` tail):**
  - `C9 = trunc(u / 5) + ((trunc(20 · u) mod 100) > 5 ? 1 : 0)` (dividing by inline `0x00000064` = `100` via `0x9293`, comparing remainder against `5` via `0x92DE`).

---

## 4. UART TX Telemetry & RX Command Specification (`9600 8N1`)

### TX Engine (`0x9300`) & Telemetry Frame (`0x9339`)

- **State Machine (`RAM 0x1A`):**
  - `2`: Wait `CC == 0` → set `0x1A = 3`, call `0x9339` to build frame in `0x1F+`.
  - `3`: `0x93B2` polls `UART1_SR` bit 7 (`TXE`), shifts `0x1B` up to `0x1C`; on last byte clears `SR` bit 6 (`TC`) and sets `0x1A = 4`.
  - `4`: `0x93EF` polls `SR` bit 6 (`TC`) → `0x1A = 2`, `CC = 0x32` (`50` × ~`9 ms` ≈ `450 ms` period).
  - Any other value: sets `0x1A = 2` and `bset [0x5235], 5` (`UART1_CR2` `RIEN`).
- **Frame Format (`0x9339`):**
  `<mode>1.12,<f1>,<f2>,<f3>,0<C6 mod 1000>,<AF bit0>,<B5 bit0>\r\n`
  - `<mode>`: `0x9F3A` returns nonzero when `0x79 >= 0x19`; `0x9342` then emits `'C'` (else `'+'`), immediately followed by the literal `1.12,`.
  - `<f1>` = 3-digit `[0x9B]/10` (`0x9355`); `<f2>` = 3-digit `[0xD3]/10` (`0x935A`); `<f3>` = 3-digit `[0x9D]/10` (`0x935F`); digits are produced by `0x9A33`/`0x9A40` with a trailing `,`. Then the literal `'0'` (`0x9368`) + 3 digits of `C6 mod 1000` (`0x936F`–`0x9382`), then `AF` bit 0 (`0x9385`) and `B5` bit 0 (`0x9393`) as `1`/`0`, then `CR` `LF`.
  - `0x9B` is a 16-bit copy of `0x72` and `0x9D` a copy of `0x76` (`0x9774`–`0x977A`). The labels "steam" and "coffee" are inferred from setpoint pairing: `0x72` is compared against `D3` (`0x8C9A`, `0x8D5D`) and `0x76` against the coffee setpoint (`0x8D27` direct `[0x10]`; `0x8CB5` via `0x9F6E`, i.e. `[0x10] − [0x97]`).

### Patched RX ISR (`0x9D2A`) & Mailbox (`0x8080`)

- **RX ISR (`0x9D2A–0x9D56`):** Reads `UART1_SR` (`0x5230`) before `UART1_DR` (`0x5231`); resets partial-pair state (`0x1D`) on UART error or non-matching byte; writes pending command to `0x1E` only on exact 2-byte complement pairs:
  - **`D3 2C` (Standby):** `0x8080` checks `B6 == 1`, `B3 == 4`, `(B5 & 0x19) == 0`, `0x78 < 0x19`, `btjf [0x5010], 1` (continue requires `PD1` **high**), `0xA5 == 0` → writes `AB–AC = 0x0001` at `0x80B6`–`0x80B8` (native timer-expired sentinel).
  - **`D7 28` (Wake):** `0x8080` checks `B6 == 1`, `B3 == 4`, calls `0x9FB0`; if `0xAB == 1` → sets `B3 = 3`, `B4 = 1` (matches native lever wake `0x8F50`).
  - Both paths fall through `jp 0x9300`.

---

## 5. Reusable Gicar Firmware Patterns

1. **C Init-Table Walker (`0x9EA3` / `0x9E14`):** Table of `(helper_ptr, len, [src,] dst)` records terminated by the null pointer word at `0x9E24`; the walker stops when the next-record pointer equals `0x9E26`. `0x9E85` zero-fills RAM, `0x9D57` copies ROM defaults (`0x9FE4` → `0x10–0x19`).
2. **Inline-Constant Helper (`0x9DCB` / `0x9DD8` / `0x9DE5`):** Reads 4-byte constant immediately following a `call` via return address at `sp+3`, loads it into RAM `0x00–0x03`, and advances the return address by 4.
3. **NTC Conversion Table (`0x80D8–0x87B1`):** 877 monotonic big-endian words (`10`→`1550`, `0.1 °C` units). Caller (`0x9746`) clamps raw ADC to `0x0398`, doubles index (`sllw x`), and calls `0x932D` (returns `0` if doubled index `< 0x58`, else `[X + 0x8080]`).
4. **Hybrid Hysteretic + Time-Proportional Software-Float Control (`0x8DE8` → `0x9583` → `0x94D6`):** State 4 selects `0.1 °C` setpoints `[0x10]` and `D3`, uses hysteretic latches (`0x0438`/`0x0456`/`0x0320`) to gate LED `AE` bit 0 (`CN6 a1`), and drives the heater SSR `AF` bit 0 (`CN5`) either via direct `D3` comparison (`0x8C9A`) or via the `C9 / 20` time-proportional software-float controller (`Kp = 5.0`, `Ki = 0.05`, `Kd = 4.0` initialized at `0x97D7–0x97E3` → `0x9CC8`, with the verified `0x9512` `Ki · setpoint` stack-offset anomaly).
5. **EEPROM Schema (`0x4000+`):** `0x4000` = auto-standby enable (`B6`), written via `0x9FC2`→`0x9F80` with `Y = 0` (`0x9F84`) and source pointer `0x00B6` (`0x97F2`); `0x4001` = `0x55` initialization magic, tested/read at `0x9F77` (`Y = 1`, `0x9F7B`) and written at `0x980A`. Both are checked/repaired in State 0 (`0x97CA`), and `0x9C21` adds `0x4000` to the offset before the indirect store (`0x9C37`).
6. **3-Wire Shift-Register Expansion (`0x9AE5`):** Outputs `AF` (`0xB1`) and `AE` (`0xB0`) serially, MSB-first, over 3 GPIO pins: `PA1` data, `PA3` clock, `PA2` latch (pulsed only for the second byte).
