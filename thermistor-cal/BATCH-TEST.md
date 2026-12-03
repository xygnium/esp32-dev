# Thermistor batch test

Plan for a future bench rig that reads every 103JL1A in inventory (over 20 parts) at the ice point, to see how much they vary. The installed circuit is in [../ambient/WIRING.md](../ambient/WIRING.md#how-the-thermistor-is-read). Not built yet.

## Why

The installed thermistor reads colder than the SHT45 beside it, and the gap grows as the air gets colder:

**Table 1: Installed thermistor minus SHT45**

| Air | Thermistor minus SHT45 | Source |
|---|---|---|
| about 25 °C | within 0.1 °C | WIRING.md, 2026-11-02 |
| 21.6 °C | −0.17 °C | SYSTEM.md sample rows, 2026-11-07 |
| 7 °C | −0.30 °C, steady | logger, 2026-11-25 |

The gap stays at 0.3 °C while the temperature changes, so it isn't sensor lag. It is inside the two parts' tolerances (thermistor ±0.5 °C, SHT45 about ±0.1 °C typical). It is not yet known which sensor it belongs to.

The batch test answers a related question: is a miss like this typical for these parts? It doesn't measure the installed thermistor, which is soldered in at the sensor end. That needs its own ice-point check in place (see [Related: installed thermistor](#related-installed-thermistor)).

## What it measures

- **Spread between parts at 0 °C.** Every part goes through the same divider and ADC, so the rig's own errors are the same for each part and drop out of the comparison.
- **Absolute error at 0 °C.** This needs the rig itself checked first: the batch mean against 0 °C is the rig's error plus the batch's mean offset, and the two can't be told apart without the rig check (Table 3).
- **Not:** the curve's shape away from 0 °C. A second point near 25 °C would show whether parts differ in Beta as well as in offset (see [Second point](#second-point-later)).

## Rig

A copy of the installed circuit on a spare ESP32 and ADS1115, so the readings go through the same scheme as the logger: ratiometric, pulsed excitation, A0 for the excitation and A1 for the tap.

**Table 2: Rig parts**

| Part | Value | Note |
|---|---|---|
| ESP32 | spare | bus 0: SDA D21, SCL D22 |
| ADS1115 | spare, at 0x48 | PGA ±4.096 V, 8 SPS, as installed |
| AO3401 | | gate on GPIO25, low = on, 100k pull-up to 3.3 V |
| Divider | 10k 0.25% | the same type as installed |
| A1 filter | 1 kΩ series, 100 nF to ground | as installed |
| Thermistor holder | screw terminal block | parts swap in seconds |
| Leads | short | no CAT5: the rig compares parts, so the long run isn't needed |

```
3.3 V ── AO3401 (GPIO25) ── energize node ──┬── A0
                                            │
                                           10k
                                            │
                               tap node ────┼── 1 kΩ ──┬── A1
                                            │          │
                                       thermistor    100 nF
                                            │          │
                                          ground ──────┘
```

- **Single channel, parts swapped one at a time.** Three parts at once on A1-A3 would need three 10k resistors, and their 0.25% tolerances add about ±0.05 °C of spread at 0 °C that isn't the thermistors.
- **Pulsed excitation, as installed.** Constant excitation self-heats the bead, by a different amount in oil than in air.

## Rig check

Before the batch, read precision resistors in the thermistor's place. 32,650 Ω is the 103JL1A table's value at 0 °C (`/home/mike/sandbox/thermistor-103JL1A/10k-2.A.txt`). This checks the divider's 10k and the 4.3 MΩ ADC-input correction (an estimate, not checked against the datasheet) at the resistance the batch will be read at.

**Table 3: Rig check**

| Resistor | Tolerance | Expect | Read |
|---|---|---|---|
| 10k | 0.1% | 9,990-10,010 Ω | |
| about 33k (32.4k or 33.2k, E96) | 0.1% | its value ±0.1% | |

A 0.1% error in resistance is about 0.02 °C at 0 °C (−5 %/°C there). If the 33k reads high or low beyond its tolerance and the 10k doesn't, suspect the input correction. That result also matters for the installed logger, which uses the same correction.

## Bath

The DO-35 is axial, with a lead out of each end. A bare part in the water leaks between its leads through the water and reads warm. So the part sits in oil, not water:

- A thin-wall test tube with a few cm of mineral oil (non-conductive), held upright in the ice bath with its oil level below the ice.
- The ice bath: an insulated container (a vacuum flask or a foam box) packed with crushed ice, topped up with cold water to fill the gaps, and stirred. Drain excess water so the ice reaches the bottom. Done properly, this is 0 °C to about ±0.01 °C.
- Ice and water from distilled water if possible. Tap water impurities lower the melting point slightly.

## Procedure

1. Number every part (a tag on one lead). Note any with different markings or packaging.
2. Do the rig check (Table 3) at room temperature.
3. Set up the bath and let the oil tube cool for 15 minutes or more.
4. For each part: put it in the terminal block, lower the bead into the oil, wait until the reading is steady (less than 0.01 °C change over a minute), then record the resistance and temperature over the next few readings.
5. Stir and top up the ice through the run. Every 5 parts or so, repeat part 1 as a check on the bath: a drift in its reading is the bath, not the parts.
6. Last of all, repeat the 33k precision resistor, to check the rig didn't drift over the run.

The oil slows the response, so each part takes a few minutes: about 2 hours for 20+ parts. The 5-part repeats show whether the bath held.

**Table 4: Record (one row per part)**

| Part | Time | Resistance (Ω) | Temperature (°C) | Spread (°C) | Note |
|---|---|---|---|---|---|
| 1 | | | | | |

## Firmware

`ads1115-probe`, unchanged. It prints the resistance, the temperature and the spread of the last 32 readings. Things to know on the rig:

- Without an SHT45 it carries on and prints no SHT45 readings.
- Without an SD card it carries on with no SD load.
- If WiFi comes up it still runs the WiFi load phases, and the `PHASE` lines can be ignored. Build step 3 is the record of whether load affects the reading (WIRING.md, Table 19a); to rule it out, record only idle-phase readings.
- At its 30 s read period the self-heating is well under 0.01 °C.

## Results

- **Spread:** the standard deviation and min-to-max of the parts' 0 °C temperatures. If most parts fall within ±0.1 °C, a 0.3 °C miss would be unusual for the batch. If they spread over ±0.5 °C, 0.3 is ordinary.
- **Batch mean against 0 °C,** once the rig check passes.
- **Choosing parts:** pick the parts closest to the table at 0 °C for future installs, and keep the readings so any of them can be corrected later.

## Second point (later)

A stirred water bath near 25 °C, with the same oil tube, and a reference that can go in water (a probe thermometer with a calibration certificate). The SHT45 can't be the reference here: it can't go in water. With 0 °C and 25 °C for each part, an offset and a Beta difference can be told apart.

## Related: installed thermistor

The installed thermistor needs its own ice-point check, through its own chain: the 10k, the filter, the ADS1115, CAT5 #2 and the input correction. Leave it connected, bag the bead (the joints aren't sealed yet, and a wet joint reads warm), keep the bag opening above the water, and put the bath under the sensor-end perfboard. Read the logger's own `temp_c` and `ratio`. About 0.00 °C means the SHT45 owns the 0.3 °C gap; about −0.3 °C means the thermistor chain does. The SHT45 stays out of the bath: in a bag it would read the bag's air, not the water.

## Open items

- Buy the 0.1% resistors for the rig check (10k and 32.4k or 33.2k).
- Buy or find a test tube, mineral oil and an insulated container.
- A reference probe thermometer, only if the second point is wanted.
