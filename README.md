<div align="center">

# Buck Converter

**A synchronous step-down converter: simulation, circuit board and control from an ESP8266.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/Buck-Converter/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Buck-Converter/actions/workflows/ci.yml)
![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU%20V2-E7352C?logo=espressif&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/Buck-Converter)](LICENSE)

[Project report (PDF, in Polish)](report/raport_buck.pdf) · [Report a problem](https://github.com/pi0trdotsys/Buck-Converter/issues)

</div>

A buck converter lowers a DC voltage by switching it on and off very quickly and smoothing the result. This student project covers the whole design: an LTspice simulation, an EAGLE schematic and board with the IR2112 gate driver and two IRF540 transistors, and a sketch for the ESP8266 that generates the control signal. Use it to learn how switching converters are designed, or as a starting point for a voltage regulator or a larger power system with a microcontroller.

## Screenshots

| Circuit board | Schematic |
|:---:|:---:|
| <img src="PCB_layout.png" width="400" alt="Circuit board layout in EAGLE with the NodeMCU module, the IR2112 driver, two transistors and three screw terminals"> | <img src="SCH_layout.png" width="400" alt="EAGLE schematic with the IR2112 driver, transistors Q3 and Q4, coil L1 and header JP3"> |
| About 81 x 70 mm, drawn in EAGLE | IR2112 driver, two transistors and the output filter |

| Simulated circuit | Simulation results |
|:---:|:---:|
| <img src="LTSpice_layout.png" width="400" alt="LTspice schematic with a 100 V source, two IRFP4668 transistors, a 100 µH coil, a 100 µF capacitor and a 500 Ω load"> | <img src="Vout_I%28L%29.png" width="400" alt="Chart of the output voltage and the coil current during the first 2 ms for five PWM duty cycles"> |
| Two transistors, 100 V input, 50 kHz | Output voltage (green) and coil current (blue) for duty cycles D from 0.3 to 0.7 |

## Features

- **Two transistors instead of a transistor and a diode:** the lower transistor replaces the usual diode, which reduces losses.
- **Input of 24–100 V DC by design:** the simulation uses 100 V. The IRF540 transistors are rated for 100 V, so the upper end leaves no margin on the board.
- **Adjustable output voltage:** it depends on the PWM duty cycle. In an ideal converter, V_out = V_in × D.
- **Control from an ESP8266:** the sketch generates two opposite signals at about 50 kHz.
- **Two simulations to compare:** one with two transistors, one with a transistor and a diode.
- **Antenna simulation:** MATLAB scripts for a 2.45 GHz inverted-F antenna on a circuit board, the second part of the project.

## Getting started

> **Warning:** the circuit is designed for up to 100 V DC, which can be dangerous to touch. Start with a low voltage from a power supply with a current limit.

1. Download the files:

   ```bash
   git clone https://github.com/pi0trdotsys/Buck-Converter.git
   ```

2. **Simulation:** open `Generic_Buck_Converter_v2 copy.asc` (two transistors) or `Generic_Buck_Converter_v2.asc` (transistor and diode) in [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) and run it.
3. **Board:** open `buck_converter.sch` and `buck_converter.brd` in EAGLE. KiCad can import the board too.
4. **Control signal:** upload `PWM_ESP8266/PWM_ESP8266.ino` to the ESP8266 from the Arduino IDE.
5. **Antenna:** run `Fcoplanar_report.m` in MATLAB with the Antenna Toolbox.

The full description is in the [project report](report/raport_buck.pdf) (in Polish).

## How it works

The IR2112 driver switches two transistors in turns. The upper one (high-side) connects the coil to the input voltage, the lower one (low-side) connects it to ground, and the coil and capacitor smooth this into a steady voltage. The longer the upper transistor is on in each cycle, the higher the output voltage.

### Connections

The input voltage goes to X1, the output is on X2, and X3 supplies the driver. The control signals are on the JP3 header. The board has no tracks between the header and the NodeMCU module, so connect them with wires.

| JP3 pin | Signal | ESP8266 pin in the sketch |
|---|---|---|
| 1 | LIN, lower transistor | GPIO4 (D2) |
| 2 | SD, turns the driver off | not used; GPIO0 (D3) is only set as an output called ENABLE |
| 3 | HIN, upper transistor | GPIO5 (D1) |
| 4 | output voltage from the R1 and R2 divider | not used |
| 5 | ground | GND |

### Dead time

The two transistors must never be on at the same time, because that would short the supply (shoot-through). Dead time is a short gap between turning one transistor off and turning the other on, when both are off.

The IR2112 does not add this gap: its two inputs work independently, so the source of the PWM signal has to provide it. The sketch works with a period of 20 µs and keeps GPIO5 high for 3 µs. It leaves 1 µs after GPIO5 goes low, but turns GPIO4 off and GPIO5 on with no gap. The IR2104, a similar driver whose model is also in this repository, generates about 520 ns by itself.

### Measurement plan

The measurements are to be made with an oscilloscope, also at 200 kHz and 300 kHz, where interesting switching effects appear. They should answer these questions:

- How do the transistor gates behave?
- Which parts get hot?
- Where does ringing appear?
- In what voltage range does the converter work stably?

Q1 is the high-side and Q2 the low-side transistor, as in the report. On the board they are Q3 and Q4.

| Waveform | Where | What it shows |
|---|---|---|
| HO (blue) | gate of Q1 | Between 0 V and about 15 V relative to V_SW (bootstrap). It shows whether the IR2112 drives the transistor correctly. |
| LO (green) | gate of Q2 | The opposite of HO, with a visible dead time. If it is lower than HO, something is wrong with the supply of the low-side part of the driver. |
| V_SW (orange) | between the source of Q1 and the drain of Q2, before the coil | The most important one: a square wave between 0 V and V_in, with ringing on the edges. It shows the state of both transistors at once, reveals the parasitics of the board and determines the interference. |
| I_L (purple) | coil L1, through a shunt resistor in series (the board has none, so it has to be added) | A triangle that rises while Q1 is on and falls while Q2 is on. Its average is the load current. |

### Interference (EMI)

EMI is energy that a circuit emits by accident and that disturbs other devices or the circuit itself. In a converter it comes mainly from the steep edges of V_SW, which cause emission in the 20–100 MHz band. At higher switching frequencies (200–300 kHz) the interference covers a wider spectrum.

## Course notes

The project was made for a university course and has two parts with separate reports: the antenna simulation in MATLAB, and the circuit board with measurements. The midterm test, held in the second-to-last class, also has two parts. It is graded on the sum of points from both, so neither part has to be passed separately.

## Tech stack

- **Board:** IR2112 driver, two IRF540 transistors, three 1N4148 diodes, NodeMCU V2 module (ESP8266)
- **Design:** LTspice, EAGLE
- **Code:** Arduino C++ for the ESP8266, MATLAB for the antenna
- **Report:** LaTeX

## Development

| Path | What is inside |
|---|---|
| `Generic_Buck_Converter_v2 copy.asc` | simulation with two transistors, the one in the picture above |
| `Generic_Buck_Converter_v2.asc` | simulation with one transistor and a diode |
| `buck_converter.cir`, `buck_converter_improved.asc` | the two-transistor version as text netlists; despite its extension, the second one is not a schematic |
| `IGP20N65F5.sub`, `IR2104.sub`, `STTH8R06D.sub` | simplified models of other parts, not used by any of the files above |
| `buck_converter.sch`, `buck_converter.brd` | EAGLE schematic and board |
| `ir2112.lbr`, `pinhead-2.lbr` | EAGLE part libraries |
| `PWM_ESP8266/` | sketch that generates the PWM signals |
| `Fcoplanar*.m` | four versions of the antenna script |
| `report/` | LaTeX source of the report and the finished PDF |

Both simulations use IRFP4668 transistors and ideal gate signals instead of a model of the driver. On every pull request, GitHub Actions builds the report from `report/raport_buck.tex`.

## Project status

Student project, with low activity. The repository has no measurements or photos of a finished board yet. Known limitations:

- **Simulation with two transistors:** the signal of the lower transistor is on together with the upper one, not in turns with it. The chart above shows that state, so do not treat it as the behavior of a real converter.
- **Board:** the logic supply of the IR2112 (VDD) is connected to its main supply (VCC). At 15 V the driver needs at least 9.5 V on its inputs, and the ESP8266 gives 3.3 V, so the signals need a level shifter.
- **Sketch:** dead time is missing on one of the two edges (see [Dead time](#dead-time)).

## License

MIT, see [LICENSE](LICENSE). The IR2112 datasheet in this repository belongs to International Rectifier and is not covered by the MIT License.
