# Battery-Free NFC LED PCB Keychain

A 44 mm circular, battery-free NFC keychain designed in KiCad. When tapped against any smartphone's NFC reader the PCB's 36 mm spiral antenna uses wireless energy via an NXP NT3H2111 NFC tag IC to light up two red 0805 LEDs while also working as a programmable NFC tag (URL, contact card, Wi-Fi share, etc.).

## How It Works
- **Wireless Power Harvesting:** A single-layer 36 mm circular PCB spiral antenna (6 turns, 0.25 mm trace width and spacing, ~2.55 µH) resonates at 13.56 MHz with the NT3H2111's 50 pF internal input capacitance.
- **LED Circuit:** The NT3H2111 rectifies the RF field onto its `VOUT` pin (~2.2–2.8 V) using a 100nF decoupling capacitor (`C1`) lighting two red 0805 LEDs (`D1`, `D2`) through 220 ohm current limiting resistors (`R1`, `R2`).
- **RF Friendly:** No copper ground pour is placed inside or underneath the antenna coil so the 13.56 MHz magnetic field is not damped. `LA` crosses under the 6 spiral turns with the help of a via trace.
- **Optional Tuning:** An empty 0805 footprint (`C2`, DNP) sits in parallel across `LA` and `LB` in case fine-tuning the resonant frequency is ever needed.

## Specs
- **Board Size:** 44 mm diameter circle (2-layer FR4, 1.6 mm, matte black soldermask, white silkscreen)
- **Keychain Hole:** Top-center mounting hole with solid FR4 margin above the coil
- **NFC IC:** NXP NT3H2111W0FTTJ (NTAG I2C plus 1K, TSSOP-8/MSOP-8, 3×3 mm, 0.65 mm pitch)
- **Antenna:** 36 mm outer diameter, 6 turns, 0.25 mm trace/0.25 mm space (~2.55 uH)

## Repository Structure
- `hardware/nfc.kicad_pro`, `hardware/nfc.kicad_sch`, `hardware/nfc.kicad_pcb` - KiCad project, schematic and PCB layout
- `hardware/nfc-parts.kicad_sym` - Custom NT3H2111 8-pin schematic symbol library
- `hardware/pcb_coils/NFC_Coil_36mm.kicad_mod` - 36 mm 6-turn spiral antenna footprint
- `hardware/gerbers/` & `hardware/gerbers.zip` - Fabrication Gerbers + drill file ready for JLCPCB
- `BOM.csv` - Bill of Materials with direct vendor URLs, shipping, and USD totals

## Assembly & Usage
1. Solder `U1` first (align Pin 1 dot with the silkscreen triangle marker), then `C1`, `R1`, `R2`, and `D1`/`D2` (cathode stripe toward `GND`). Leave `C2` as it is.
2. Hold the back (`TAP PHONE HERE`) against the NFC antenna area of any Android or iPhone, both red LEDs will light up instantly with no battery required.
3. Use any NFC writer app (such as NFC Tools) to write a URL, contact card or custom record to the tag.
