# Battery Free NFC LED PCB Keychain

![](images/3d-render-front.jpg)

This a 44mm circular keychain pcb that was made in KiCad. It has a NT3H2111 chip that uses the nfc signals from mobiles and other devices to light up two leds without using any sort of power supply like a battery.

## How It Works
This was my first experience with NFC related PCB's so i had to use AI to help me decipher the datasheets and which chip i'd have required. Basically the big copper loop in the board acts as an antenna. When a NFC supported phone is placed near the pcb, it picks up the signals and uses it to light the leds.

The NT3H2111 chip converts the signals to a voltage of around ~2.4V and supplies it through its VOUT pin. For ensuring consistent voltage delivery i used a 100nF capacitor and two 220 ohm resistors so the leds dont burn out.

The PCB also serves as an nfc tag so you can add any text or a link to the tag which would show up when tapped on a NFC supported device.

## What I learnt
- I learnt how to design a custom part in KiCad
- Learnt to use the PCB coil creator plugin
- Learnt that we never place a ground pour on these types of pcbs as they would then interfere with the spiral antenna.
- Learnt how to add soldermasks to make the pcbs in different colours
- Learnt to add a keychain hole in the pcb

## Pictures

### Schematic
![](images/schematic.jpg)

### Custom NT3H2111 Symbol
![](images/symbol-nt3h2111.jpg)

### PCB Layout
![](images/pcb-layout.jpg)

## Specs
- Board Size: 44 mm diameter circle (2 layer)
- Keychain Hole: 4.6 mm diameter
- NFC IC: NXP NT3H2111W0FTTJ
- Antenna: 36 mm diameter, 6 turns

## Repository Structure
- hardware/ - All kicad files and gerbers
- images/ - screenshots of the 3d render, custom NT3H2111 symbol and final pcb
- BOM.csv - Bill of Materials

## Assembly & Usage
1. Solder all components starting from U1. Leave C2 empty.
2. Hold the back of the pcb near any NFC supported Android or iPhone, both red LEDs will light up instantly.
3. Use any NFC writer app to write any custom text/link to the tag.
