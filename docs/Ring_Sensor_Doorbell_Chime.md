# Making My Wired Doorbell Talk to Ring Alarm

My doorbell is an old two-note mechanical chime with plungers and a spring. It works fine, as long as I happen to be close enough to hear it. I already have Ring Alarm in the apartment, so I wanted a doorbell press to show up there too, and to trigger an automation that announces someone is at the door.

I didn't want to replace the chime or buy a video doorbell. It turns out a Ring Alarm Contact Sensor (2nd Gen) is basically a reed switch with a radio attached. If something other than the magnet opens and closes that switch, Ring doesn't know the difference. So the plan: let the doorbell work a small relay, and let the relay work the sensor.

![Wiring diagram](08-wiring-diagram.png)

## How it works

The sensor detects its magnet with a reed switch, labeled **RS1** on the board. Magnet nearby, RS1 closes and Ring says **closed**. Magnet gone, RS1 opens and Ring says **open**.

In this build the magnet isn't used at all. A relay's normally closed (NC) contact is wired across RS1 instead:

| State | Relay coil | Relay NC contact | Ring reports |
|---|---|---|---|
| Idle | Off | Closed (shorts RS1) | Closed |
| Doorbell pressed | Energized | Open | **Open** |
| Released | Held briefly by the capacitor, then off | Closes again | Closed |

The relay is powered from the chime itself. A bridge rectifier turns the chime's AC into DC for the 24 V relay coil, and a capacitor keeps the relay pulled in for a moment after the button is released, so a quick tap still registers. No doorbell voltage ever reaches the sensor.

## Before you start

- **Disarm Ring Alarm** before opening the sensor. Opening the case trips the tamper switch.
- Opening and soldering the sensor **voids its warranty**.
- The doorbell circuit is low-voltage AC, usually 16-24 V. **Never connect doorbell wires directly to the sensor.** Leave the doorbell transformer alone: its primary side is 120 V mains.

## Parts

| Part | Notes |
|---|---|
| Ring Alarm Contact Sensor (2nd Gen) | Model 5AT3S2, 2× CR2032 |
| [SRD-24VDC-SL-C relay](https://a.co/d/01mj4BHI) | Bare 24 V DC relay with COM, NC and NO. $7.99 on Amazon when I bought it |
| [Bridge rectifier](https://www.amazon.com/dp/B081RHY6RB) | 1 A, 50 V or higher (DB107, W04M or similar). $5.99 for 10 on Amazon when I bought it |
| [Electrolytic capacitor](https://www.amazon.com/dp/B0F8C3VQ8J) | 470-1,000 µF, **35 V or higher** (50 V preferred). I used a Rubycon 1,000 µF 50 V low-ESR, 16 × 25 mm radial. $8.99 for 8 on Amazon when I bought it |
| [1N4007 diode](https://www.amazon.com/dp/B0FC2CQF24) | Absorbs the voltage spike when the relay coil switches off. $5.99 for 125 on Amazon when I bought it |
| 3× 2-pin screw terminals, 5.08 mm | J1 and J2 on the relay board, plus one on the sensor as a quick disconnect |
| Double-sided perfboard, 24 × 10 holes | Columns A-X, rows 01-10 |
| Wire | 26-30 AWG for the sensor leads; 22-24 AWG two-conductor cable from the board to the sensor; 22 AWG for the chime side |

Tools: soldering iron with a fine tip, a tiny flat screwdriver, a multimeter (AC volts, resistance, continuity), a small drill or pin vise with a 2-3 mm bit, heat-shrink, and a short jumper wire for testing.

![The perfboard I'm using: 24 x 10 holes](12-perfboard.jpg)

## Step 1: Open the sensor

1. Slide the sensor off its mounting bracket and pop out both CR2032 batteries.
2. I used a tiny screwdriver to pry the battery cover plate off from the **flat side** of the sensor, working slowly along the edge until it popped off.
3. Lift the circuit board out of the front shell.

![Sensor disassembled: front shell, circuit board, battery cover plate](01-sensor-disassembled.jpg)

![Circuit board seated in the front shell](02-board-in-front-shell.jpg)

## Step 2: Find the reed switch and the tamper switch

**Component side:** the glass tube labeled **RS1** along the top edge is the reed switch. Each end of the tube is soldered to a pad, and those two pads are where the relay wires go.

![RS1 reed switch on the component side](03-component-side-rs1.jpg)

**Battery side:** **SW3** is the tamper switch. It pokes through a slot in the battery cover plate and is held down by the mounting bracket. If it lifts, Ring reports a tamper.

![SW3 tamper switch on the battery side](04-battery-side-sw3.jpg)

![Tamper slot in the battery cover plate](05-battery-plate-tamper-slot.jpg)

## Step 3: Test before soldering anything

1. Put the batteries back in. Set the Ring magnet aside; it isn't part of this build.
2. The Ring app should show the sensor as **open**.
3. Touch a jumper wire across the two RS1 pads. The app should flip to **closed**, and back to **open** when you pull the jumper away.

If the app doesn't follow the jumper, stop here and figure out why before you heat up the iron.

## Step 4: Drill the wire hole

With the board out of the shell, drill a 2-3 mm hole in the front shell, close to where the board sits, so the sensor leads have a short run. Clean off the burrs so they can't nick the insulation.

## Step 5: Solder the leads to RS1

1. Pull the batteries again.
2. Tin the ends of two thin wires (26-30 AWG), a few inches long.
3. Solder one wire to each RS1 end pad. Polarity doesn't matter.
4. Keep the iron contact short, and **don't bend, pull or lever against the glass tube**. It cracks easily.
5. Feed the wires out through the hole, and add a dab of hot glue inside so a tug on the wires can't pull on the pads.

<!-- TODO: add a photo of the soldered leads -->

## Step 6: Add the quick disconnect

Instead of running the sensor leads all the way to the relay board, I terminate them in a 2-pin screw terminal right at the sensor. That way the sensor can come off the wall, or the board can be swapped, without any soldering.

![2-pin screw terminal used as the quick disconnect](11-quick-disconnect.jpg)

1. Trim the two RS1 leads to length and solder them to the screw terminal's two pins. Cover each joint with heat-shrink.
2. Glue the terminal to the outside of the shell, next to the wire hole. Keep it clear of the side that slides onto the mounting bracket and of the tamper slot.
3. Seat the board back in the shell without pinching the wires, snap the battery cover plate back on, and put the batteries in.
4. Slide the sensor onto its bracket and check that the app doesn't report a tamper. If it does, the case isn't fully seated or the terminal is in the way.
5. Repeat the jumper test from Step 3, this time across the two screw terminals.

<!-- TODO: add a photo of the terminal mounted on the sensor -->

## Step 7: Check the doorbell voltage

The chime has **REAR / TRANS / FRONT** terminals. This build uses **TRANS** and **FRONT**. **REAR** isn't used.

![Chime terminals: TRANS and FRONT used, REAR unused](06-chime-terminals.jpg)

Set the meter to AC volts and probe TRANS and FRONT while someone holds the doorbell button. After the rectifier and capacitor, the DC voltage is about **1.4 times** that reading:

| Measured AC | DC at the relay coil | What to do |
|---|---|---|
| About 16 V | About 21-22 V | Fine. The 24 V relay pulls in reliably at this. |
| About 24 V | About 33 V | Too much for a 24 V coil. Fit a **680 Ω, 1 W** resistor in place of LK1. |

<!-- TODO: record the measured voltage here -->

## Step 8: Identify the relay pins

The SRD-24VDC-SL-C has five pins, and mine has **NC** and **NO** printed right on the base next to their pins (they read upside down depending on how you hold it, which had me thinking it had two NO pins for a minute).

![Relay base: NC, NO, COM and the two coil pins](09-relay-pinout.jpg)

| Pin | Where it is | Function |
|---|---|---|
| NC | Corner, marked NC | To the sensor |
| NO | Other corner on the same end, marked NO | Not used |
| COM | Middle of the opposite end | To the sensor |
| Coil × 2 | The two corners next to COM | From the rectifier. No polarity, but see the diode note |

Double-check with a meter before soldering:

1. With the relay unpowered, set the meter to continuity.
2. **COM to NC** should beep. **COM to NO** should not.
3. Measure across the two coil pins. Expect about **1.6 kΩ**.

## Step 9: Pick the capacitor

The capacitor keeps the relay pulled in after the button is released. Rough rule: **hold time ≈ 2 × coil resistance × capacitance**. With the relay's 1.6 kΩ coil:

| Capacitor | Approximate hold |
| --- | --- |
| 4.7 µF | A few hundredths of a second |
| 470 µF | About 1.5 s |
| 1,000 µF | About 3 s |

I'm using the **1,000 µF 50 V** Rubycon from the parts list, which gives about 3 s of hold with plenty of voltage margin even on a 24 V AC transformer.

**The voltage rating matters more than the capacitance.** The circuit sits at 22 V or more, so the capacitor has to be rated **35 V or higher**. Run a capacitor above its rating and it can bulge, leak or burst.

## Step 10: Build the relay board

![Relay board layout on the 24 x 10 perfboard](10-relay-board-layout.png)

Mount the lowest parts first (the link), then the rectifier, then the capacitor, the screw terminals, and the relay last.

| Ref | Part | Board position |
| --- | --- | --- |
| J1 | Screw terminal, chime input | A07, A05 |
| BR1 | Bridge rectifier | ~ at C07 and C05, + at F07, − at F05. Follow the marks printed on the part |
| C1 | Capacitor | + at I07, − at I05. The stripe on the can is − |
| LK1 / R1 | Wire link (16 V AC) or 680 Ω 1 W resistor (24 V AC) | K10 to M10 |
| K1 | Relay | COM N06, coil O08 and O03, NC T08, NO T03 (unused) |
| D1 | 1N4007, on the **underside** | Across the coil pins O08 and O03, stripe toward O08 (+) |
| J2 | Screw terminal, output to the sensor | NC at W08, COM at W06 |

Traces on the underside:

- **+ rail along row 10:** F07 up to F10, across to O10, down to the coil at O08. C1 + joins at I10, and LK1 / R1 sits in the rail at K10-M10.
- **− rail along row 01:** F05 down to F01, across to O01, up to the coil at O03. C1 − joins at I01.
- **Sensor:** COM N06 along row 06 to W06, and NC T08 along row 08 to W08. Both run under the relay.
- **Input:** A07 to C07, and A05 to C05.

C1's position assumes 5 mm lead spacing (two holes). A 16 mm can like the 1,000 µF 50 V Rubycon usually has 7.5 mm spacing, so check yours: either bend the legs in to fit I07 and I05, or put the + leg at I08 instead (it still joins the + rail at I10). The can is about 16 mm across, so it sits close to the rectifier; nudge it toward the relay side if they touch.

The relay's pins are metric, about 12 mm apart, so they don't land exactly on the 0.1 in grid. Press the relay onto the board to mark its holes, then nudge the pins or open the holes slightly.

<!-- TODO: add a photo of the finished relay board -->

## Step 11: Hook it up

1. Turn off the doorbell transformer at the breaker, or at least make sure nobody presses the button while you work.
2. **J1:** run two 22 AWG wires from the chime's **TRANS** and **FRONT** screws, alongside the existing wires. Either way round is fine.
3. **J2 to the sensor:** run a two-conductor cable from J2 to the quick disconnect on the sensor. NC and COM go to the two screws; polarity doesn't matter.
4. Mount the board inside or next to the chime housing, clear of the plungers. Double-sided foam tape works.

![Chime with the cover off](07-chime-overview.jpg)

## Step 12: Set up Ring and the announcement

- Rename the sensor something obvious, like "Doorbell".
- Leave it **out of the alarm modes** so a doorbell press never sets off the siren.
- For the announcement, an Alexa routine works: **when the Doorbell sensor opens**, have Alexa say "Someone's at the door."

## Step 13: Test

1. Restore power and press the doorbell. You should hear the relay click along with the chime.
2. The Ring app should log **open**, then **closed** again a moment later.
3. Try a quick tap and a long press, and check that both register.

<!-- TODO: add a screenshot of the Ring app event history -->

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Relay never clicks | Rectifier miswired, or D1 in backwards (that shorts the supply) | Recheck the ~ / + / − connections and the diode direction |
| Relay buzzes while the button is held | Capacitor too small, missing, or backwards | Fit a 470-1,000 µF 50 V capacitor, stripe to − |
| Quick taps don't register | Hold time too short | Use a larger capacitor |
| Sensor stays open too long | Hold time too long | Use a smaller capacitor |
| Relay or resistor runs hot | Coil overvolted on a 24 V AC transformer | Fit or increase R1 |
| Sensor always reads open | Wire on NO instead of NC, a loose quick-disconnect screw, or a broken RS1 lead | Redo the continuity check, tighten the terminals, check the solder joints |
| Tamper alert | SW3 not pressed | Reseat the case on its bracket; make sure the terminal or wires aren't holding it off |
| Announcement doesn't play | Alexa routine not firing from the Ring sensor | Re-create the routine and test with the jumper; check the Ring and Alexa link |

## Where it stands

Counting only the one piece of each part that goes on the board, the cost is about $9.76: the $7.99 relay, a rectifier (about $0.60, from a 10-pack at $5.99), a capacitor (about $1.12, from an 8-pack at $8.99) and a diode (under $0.05, from a 125-pack at $5.99). The screw terminals, perfboard and wire came from the junk drawer.

The parts are in hand but the circuit isn't built yet. Next up is building the relay board, mounting it at the chime, and seeing how reliably the announcement fires day to day.
