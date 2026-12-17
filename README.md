# Doorbell Chime to Ring Alarm Bridge

Turn an ordinary wired doorbell into a Ring Alarm event, without replacing the chime or buying a video doorbell.

A small relay board sits at the doorbell chime. When someone presses the button, the relay opens a modified **Ring Alarm Contact Sensor (2nd Gen)**, Ring logs an "open" event, and an automation (an Alexa routine, for example) can announce that someone is at the door. The chime keeps ringing as before.

![Wiring diagram](docs/08-wiring-diagram.png)

## How it works

The Ring contact sensor is a reed switch (RS1) with a radio attached. Normally a magnet closes RS1 ("door closed"), and moving the magnet away opens it ("door open").

This project replaces the magnet with the **normally closed (NC) contact** of a 24 V relay, wired across RS1:

| State | Relay | Ring reports |
| --- | --- | --- |
| Idle | Off, NC closed | Closed |
| Doorbell pressed | Energized, NC open | **Open** |
| Released | Held for ~1-3 s by a capacitor, then off | Closed |

The relay is powered by the chime circuit itself. A bridge rectifier converts the chime's 16-24 V AC to DC, and a capacitor holds the relay in briefly so even quick taps register. No doorbell voltage reaches the sensor.

## Bill of materials

| Qty | Part | Notes |
| --- | --- | --- |
| 1 | Ring Alarm Contact Sensor (2nd Gen) | Model 5AT3S2 |
| 1 | [SRD-24VDC-SL-C relay](https://a.co/d/01mj4BHI) | Bare 24 V DC relay with COM / NC / NO |
| 1 | [Bridge rectifier](https://www.amazon.com/dp/B081RHY6RB) | 1 A, 50 V or higher (DB107, W04M or similar) |
| 1 | [Electrolytic capacitor](https://www.amazon.com/dp/B0F8C3VQ8J) | 470-1,000 µF, **35 V or higher** (50 V preferred). Prototype uses 1,000 µF 50 V |
| 1 | [1N4007 diode](https://www.amazon.com/dp/B0FC2CQF24) | Coil flyback protection |
| 3 | 2-pin 5.08 mm screw terminals | Chime input, sensor output, quick disconnect on the sensor |
| 1 | Double-sided perfboard, 24 × 10 holes | Columns A-X, rows 01-10 |
| 1 | 680 Ω 1 W resistor | Only if the chime transformer is 24 V AC |
| - | Wire | 26-30 AWG (sensor leads), 22-24 AWG two-conductor cable, 22 AWG (chime side) |

## Build overview

1. Open the sensor and find the RS1 reed switch and SW3 tamper switch.
2. Test with a jumper across the RS1 pads before soldering anything.
3. Drill a small wire hole in the sensor shell and solder leads to the RS1 pads.
4. Terminate the leads in a screw terminal on the sensor (quick disconnect).
5. Measure the chime voltage across TRANS and FRONT while the button is held.
6. Confirm the relay pins (NC and NO are printed on the relay base; check COM-NC continuity).
7. Build the relay board from the layout.
8. Connect the board to the chime and to the sensor, then set up Ring and the announcement.

Full step-by-step instructions, photos, board coordinates and troubleshooting are in **[docs/Ring_Sensor_Doorbell_Chime.md](docs/Ring_Sensor_Doorbell_Chime.md)**.

![Relay board layout](docs/10-relay-board-layout.png)

## Repository layout

```text
.
├── LICENSE                             # CC BY 4.0
├── README.md
└── docs/
    ├── Ring_Sensor_Doorbell_Chime.md   # full how-to
    ├── 01-sensor-disassembled.jpg
    ├── 02-board-in-front-shell.jpg
    ├── 03-component-side-rs1.jpg
    ├── 04-battery-side-sw3.jpg
    ├── 05-battery-plate-tamper-slot.jpg
    ├── 06-chime-terminals.jpg
    ├── 07-chime-overview.jpg
    ├── 08-wiring-diagram.png
    ├── 09-relay-pinout.jpg
    ├── 10-relay-board-layout.png
    ├── 11-quick-disconnect.jpg
    └── 12-perfboard.jpg
```

The how-to references its images by filename, so keep them in the same folder.

## Safety

- The doorbell circuit is low-voltage AC (usually 16-24 V). **Never connect doorbell wires directly to the sensor.**
- Don't open the doorbell transformer. Its primary side is 120 V mains.
- Use a capacitor rated **35 V or higher**. The rectified supply runs at about 22 V or more, and an underrated capacitor can bulge, leak or burst.
- Disarm Ring Alarm before opening the sensor, and keep the modified sensor **out of your alarm modes** so a doorbell press can't set off the siren.

## Disclaimer

This is an independent hobby project and is not affiliated with, endorsed by, or supported by Ring LLC or Amazon. "Ring" and "Ring Alarm" are trademarks of their respective owners. Modifying the sensor voids its warranty. Build at your own risk.

## License

This work, including the documentation, diagrams and photos, is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You're free to share and adapt it for any purpose, including commercially, as long as you give appropriate credit, link to the license, and indicate if changes were made.
