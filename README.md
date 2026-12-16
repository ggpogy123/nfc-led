# Battery-Free NFC LED PCB Keychain

A 44 mm circular, battery-free NFC keychain designed in KiCad 10. When tapped against any smartphone's 13.56 MHz NFC reader, the PCB's integrated 36 mm spiral antenna harvests wireless energy via an NXP NT3H2111 NFC tag IC to light up two red 0805 LEDs while also working as a programmable NDEF NFC tag (URL, contact card, Wi-Fi share, etc.).

## How It Works
- **Wireless Power Harvesting:** A single-layer 36 mm circular PCB spiral antenna (6 turns, 0.25 mm trace width and spacing, ~2.55 µH) resonates at 13.56 MHz with the NT3H2111's 50 pF internal input capacitance.
- **LED Drive Circuit:** The NT3H2111 rectifies the RF field onto its `VOUT` pin (~2.2–2.8 V), buffered by a 100 nF decoupling capacitor (`C1`), driving two low-forward-voltage red 0805 LEDs (`D1`, `D2`) through 220 Ω current-limiting resistors (`R1`, `R2`).
- **RF-Friendly Layout:** No copper ground pour is placed inside or underneath the antenna coil so the 13.56 MHz magnetic field is not damped. `LA` crosses under the 6 spiral turns via a short bottom-layer (`B.Cu`) via bridge.
- **Optional Tuning:** An unpopulated 0805 footprint (`C2`, DNP) sits in parallel across `LA` and `LB` in case fine-tuning the resonant frequency is ever needed.

## Specs
- **Board Size:** 44 mm diameter circle (2-layer FR4, 1.6 mm, matte black soldermask, white silkscreen)
- **Keychain Hole:** Top-center mounting hole with solid FR4 margin above the coil
- **NFC IC:** NXP NT3H2111W0FTTJ (NTAG I²C plus 1K, TSSOP-8 / MSOP-8, 3×3 mm, 0.65 mm pitch)
- **Antenna:** 36 mm outer diameter, 6 turns, 0.25 mm trace / 0.25 mm space (~2.55 µH)
- **DRC Status:** 0 Errors, 0 Warnings, 0 Unconnected Items

## Bill of Materials (BOM)
Full pricing, direct product links, and shipping breakdown are in [`BOM.csv`](./BOM.csv) (live rate reference: 1 USD = ₹92.13 INR).

| Designator | Part | Package | Qty | LCSC Part # | Notes |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `U1` | NXP NT3H2111W0FTTJ | TSSOP-8 / MSOP-8 (3×3 mm) | 1 | [C2654884](https://www.lcsc.com/product-detail/C2654884.html) | NFC energy-harvesting tag IC |
| `C1` | 100 nF 50 V X7R | 0805 | 1 | [C49678](https://www.lcsc.com/product-detail/C49678.html) | `VOUT` decoupling capacitor |
| `R1`, `R2` | 220 Ω 5% 1/8 W | 0805 | 2 (MOQ 100) | [C114742](https://www.lcsc.com/product-detail/C114742.html) | LED current-limiting resistors |
| `D1`, `D2` | Red LED (1.8–2.2 V Vf) | 0805 | 2 | [C965812](https://www.lcsc.com/product-detail/C965812.html) | Status / glow LEDs |
| `C2` | DNP (Tuning Cap) | 0805 | 0 | — | Leave unpopulated |
| `L1` | 36 mm Spiral Antenna | PCB Copper (`F.Cu`) | 1 | — | Generated via KiCad PCB Coil Creator |

## Repository Structure
- `hardware/nfc.kicad_pro`, `hardware/nfc.kicad_sch`, `hardware/nfc.kicad_pcb` — KiCad 10 project, schematic, and PCB layout
- `hardware/nfc-parts.kicad_sym` — Custom NT3H2111 8-pin schematic symbol library
- `hardware/pcb_coils/NFC_Coil_36mm.kicad_mod` — 36 mm 6-turn spiral antenna footprint
- `hardware/gerbers/` & `hardware/gerbers.zip` — Fabrication Gerbers + Excellon drill file ready for JLCPCB
- `cart-screenshots/` — Live LCSC and JLCPCB cart screenshots
- `BOM.csv` — Bill of Materials with direct vendor URLs, shipping, and USD totals

## Assembly & Usage
1. Solder `U1` first (align Pin 1 dot with the silkscreen triangle marker), then `C1`, `R1`, `R2`, and `D1`/`D2` (cathode stripe toward `GND`). Leave `C2` unpopulated.
2. Hold the back (`TAP PHONE HERE`) against the NFC antenna area of any Android or iPhone — both red LEDs will light up instantly with no battery required.
3. Use any free NFC writer app (such as NFC Tools) to write a URL, contact card, or custom NDEF record to the tag.
