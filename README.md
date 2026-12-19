# Mixed Signal Audio Monitor

Breadboard electronics exploration built around an **NE555P** astable oscillator, passive RC filtering, a **~2.5 V** single-supply bias/summing stage, **LM358P** conditioning and an **LM386N** audio output stage, paired with an **Arduino Nano** for ADC waveform plots, interrupt-based frequency measurement and an over-frequency LED indicator.

![KiCad Schematic](docs/img/kicad_schematic.png)
![Breadboard Photo](docs/img/breadboard_photo.jpg)

## Power & Grounding
- Isolated `5 V` rails (bench supply for the analog stages, USB for the Arduino Nano) share a common `GND` reference.

## Operating Modes (Not Parallel)
During final verification, connecting the speaker and the Arduino Nano at the same time did **not** work concurrently:
- **Speaker connected:** Audible oscillation works, while Arduino frequency logging drops out under the speaker load.
- **Speaker disconnected:** Arduino Nano logs frequency via `interrupt_freq_counter` and plots waveforms via `analog_read`.

## What Was Built & Measured
- Verified voltage dividers, transistor switching, NE555P astable operation, high-pass vs. low-pass RC filtering, and `~2.5 V` bias nodes. Fixing an `LM358P` input/biasing mismatch (replacing a `100 kΩ` resistor with `10 kΩ` on `R6`) brought `LM358P` pin 3 oscillation into a healthier range.
- Verified `LM386N` rails (`~4.92 V` on pin 6, `~2.47 V` on pin 7, `10 µF` decoupling on pin 7), tested `~1.4 kHz` and `960 Hz` pitch shifts, and observed sharper/louder output with high-pass filtering plus clipping as supply voltage rose.
- Built `analog_read` (cleaner Serial Plotter waves at `74880` baud with high-pass filtering vs. low-pass loading), `interrupt_freq_counter` and a `status_indicator` LED sketch.
- Captured the circuit in KiCad.

![Square Waves Visualization](docs/img/square_waves_analog_read.png)
![Interrupt Frequency Counter](docs/img/interrupt_frequency_counter.png)

## Known Bugs & Limitations
- Speaker loading prevents logging frequency via Arduino.
- Putting trigger/indicator work inside the no-interrupts section inflated measured frequency over time.
- Probing the live audio node caused erratic speaker behavior during late tests.

## Bill of Materials (BOM)
Full export: [bom.csv](hardware/exports/bom.csv)

| Reference | Qty | Value | Notes |
| :--- | :---: | :--- | :--- |
| `A1` | 1 | `Arduino_Nano_v3.x` | ADC plotting & interrupt frequency checks |
| `C1,C2,C7` | 3 | `100nF` | Timing / filtering |
| `C3,C4,C5,C6,C8` | 5 | `10μF` | Biasing / filtering |
| `C9,C10` | 2 | `100μF` | Coupling capacitance |
| `D1` | 1 | `LED` | Indicator |
| `LS1` | 1 | `Speaker` | Tested separately from Nano frequency logging |
| `R1,R3,R4,R5,R6,R7,R8` | 7 | `10 kΩ` | Filtering / protection resistors |
| `R2` | 1 | `5 kΩ` | Oscillator timing |
| `R9` | 1 | `Potentiometer` | Adjustable resistance |
| `R10,R11` | 2 | `1 kΩ` | Protection resistors |
| `U1` | 1 | `NE555P` | Astable oscillator |
| `U2` | 1 | `LM358` | Conditioning / buffer stage |
| `U3` | 1 | `LM386` | Audio output stage |

## Repo Layout
- `firmware/`: `analog_read`, `interrupt_freq_counter`, `status_indicator`
- `hardware/kicad/`: `main.kicad_pro`, `main.kicad_sch`
- `hardware/exports/`: `main_schematic.pdf`, `main_schematic.svg`, `bom.csv`
- `docs/img/`: schematic image, breadboard photo (speaker disconnected), plotter/monitor captures

## License
MIT License - see [LICENSE](LICENSE).
