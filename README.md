# Formula SAE Shift-Interrupt Circuit

555 one-shot with Schmitt-trigger input conditioning, built for Vanderbilt University Motorsports (VUM-27, 2027 season).

The circuit produces one fixed-length output pulse each time the shift switch is pressed. A 74HC14 Schmitt trigger conditions the debounced switch signal, and an NE555 one-shot sets the pulse length with a 2.2 µF timing capacitor and a single resistor, R1. Built on perfboard after breadboard testing.

**Status:** Built and tested · Test report ELE-TR-001 Rev B, December 2026

![Breadboard build](breadboard.jpg)

*Breadboard build. One Arduino supplies power, the second reads the 555 output.*

![Schematic](schematic.png)

*Schematic with the second Schmitt inverter.*

## Results

Three versions were built by changing only R1. Measured widths agree with T = 1.1 · R1 · C1 to within about 3%.

| Target | R1 | Calculated | Measured |
|---|---|---|---|
| 60 ms | 24.7 kΩ | 59.8 ms | 58 ms |
| 70 ms | 29.2 kΩ | 70.7 ms | About 71 ms |
| 80 ms | 33 kΩ | 79.9 ms | About 80 ms |

## How it works

- The switch junction is debounced (1 kΩ in parallel with a diode, 4.7 µF, 15 kΩ pull-up).
- Two 74HC14 inverters in series shape the edge so the 555 triggers on press, not release.
- A 3.3 nF capacitor couples the falling edge into 555 pin 2, with a 15 kΩ pull-up.
- The NE555 one-shot output pulse width is set by R1 and the 2.2 µF timing capacitor. The control pin is filtered with 68 nF.

## Test setup

- Supply: Arduino A on USB, 5 V rail
- Reader: Arduino B on 555 pin 3, serial at 115200 baud
- Each stage was checked in signal order, switch to 555 output, reading voltages with the second Arduino used as a voltmeter. A fault was assumed to be at the first stage that disagreed with its expected level.

## Faults found and fixed

1. **Pulse on release, not press.** The first inverter's output goes high on a press, and the coupling capacitor only passes a falling edge to the 555. Adding a second inverter makes the falling edge happen on the press.
2. **Output stuck high.** With nothing pressed, 555 pin 3 read 5 V. Pin 5 was wired directly to ground instead of reaching ground through the control-pin capacitor. Rewiring fixed it.
3. **Wrong Arduino.** Some readings were wrong because the voltmeter sketch was running on the power-supply Arduino instead of the reader.
4. **Press had no effect.** Every stage up to the second inverter was correct and the 555 pulsed when pin 2 was touched to ground. Reseating the coupling capacitor leg fixed it, most likely a poor breadboard contact.

## Uncertainty

Capacitor tolerance (10 to 20%, typical electrolytic, part not measured) dominates the pulse-width uncertainty. Timing resistor tolerance is about 5%. All three measured widths land within about 3% of calculated, inside the expected tolerance.

## Notes

Full test report: ELE-TR-001 Rev B. Master copy lives in the Vanderbilt Motorsports documentation archive.
