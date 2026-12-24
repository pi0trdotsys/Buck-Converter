# Buck Converter

**Step-down (buck) converter design project · Projekt przetwornicy obniżającej napięcie**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![License](https://img.shields.io/github/license/pi0trdotsys/Buck-Converter)](LICENSE)

A synchronous **buck** (step-down) converter design built around the IR2112 gate driver and two IRF540 power MOSFETs. The project has an **LTspice** simulation, an **Eagle** schematic and board, and a sketch for an ESP8266 that generates the PWM signal.

## Schematics and results

### LTspice schematic
![LTspice schematic](LTSpice_layout.png)

### Eagle schematic
![Eagle schematic](SCH_layout.png)

### PCB layout
![PCB layout](PCB_layout.png)

### Simulation results
V(vout) and I(L1) waveforms for PWM duty cycle D = 0.3 – 0.7:
![Output voltage and inductor current](Vout_I%28L%29.png)

## Features

- Input voltage: 24–100 V DC by design, 100 V in the simulation. The IRF540 transistors are rated for 100 V, so the upper end leaves no margin on the board
- Output voltage: adjustable (depends on PWM)
- Topology: H half-bridge with a buck converter
- Control: PWM signal (e.g. from an ESP8266)
- Main parts on the board: IR2112 driver, 2× IRF540 MOSFET, 3× 1N4148 diode, NodeMCU V2 module (ESP8266)

## Tech stack

- **LTspice** simulation: schematics `Generic_Buck_Converter_v2.asc` (one transistor and a diode) and `Generic_Buck_Converter_v2 copy.asc` (two transistors, the one in the picture above), both with IRFP4668 transistors and ideal gate signals instead of a driver model
- Text netlists of the two-transistor version: `buck_converter.cir` and `buck_converter_improved.asc`
- Models of other parts that none of these files uses: `IGP20N65F5.sub`, `IR2104.sub`, `STTH8R06D.sub`
- **Eagle** schematic and board (`buck_converter.sch`, `buck_converter.brd`, libraries `ir2112.lbr`, `pinhead-2.lbr`)
- **ESP8266** PWM sketch in `PWM_ESP8266/PWM_ESP8266.ino`
- **MATLAB** scripts (`Fcoplanar*.m`)
- **LaTeX** project report in `report/` (compiled: `report/raport_buck.pdf`, in Polish)

## Getting started

1. Open `Generic_Buck_Converter_v2 copy.asc` (two transistors) or `Generic_Buck_Converter_v2.asc` (transistor and diode) in LTspice. `buck_converter_improved.asc` is a text netlist despite its extension, not a schematic.
2. Open `buck_converter.sch` / `buck_converter.brd` in Eagle to inspect the schematic and PCB.
3. Upload `PWM_ESP8266/PWM_ESP8266.ino` to an ESP8266. The sketch drives GPIO5 (D1) and GPIO4 (D2) as complementary outputs at about 50 kHz (20 µs period, GPIO5 high for 3 µs) with dead time on one of the two edges only (see [Dead time](#dead-time)). GPIO0 (ENABLE) is set as an output, but the sketch does not use it yet.
4. The full report is in [`report/raport_buck.pdf`](report/raport_buck.pdf) (Polish).

## Applications

This project can be used as:

- a voltage regulator for powering electronic devices,
- a base for learning how to design switching converters,
- part of a larger power system (e.g. with an IoT microcontroller),
- the voltage range in which the converter operates stably

## What will be measured and analysed?

How do the transistor gates behave?
Which components heat up?
Where do ringing/beating effects appear?

## Measurements

Measurements are taken with an oscilloscope. At **200 kHz and 300 kHz** interesting switching phenomena appear, which will be analysed in detail.

## Dead time

In a bridge with two transistors (high-side + low-side) both must never be on at the same time, because that would short the supply (shoot-through).

Dead time is a short gap between turning one transistor off and turning the other on, during which both are off.

The IR2112 on the board does not add it: its high-side and low-side inputs work independently, so the PWM source has to provide the gap. The sketch in this repository leaves 1 µs after GPIO5 goes low, but switches GPIO4 off and GPIO5 on with no gap. (An IR2104, the driver from the `.sub` model, generates ~520 ns in hardware.)

## Waveforms to investigate

Q1 is the high-side and Q2 the low-side transistor, as in the report. On the board they are Q3 and Q4.

1. **HO** (blue) - gate of Q1 (high-side). Swings between 0 V and ~15 V relative to V_SW (bootstrap). Lets you check whether the IR2112 drives the transistor correctly.

2. **LO** (green) - gate of Q2 (low-side), complementary to HO with visible dead time. If its amplitude is lower than HO, there is a problem with the supply of the low-side part of the driver.

3. **V_SW** (orange) - the node between the source of Q1 and the drain of Q2, i.e. the power output before the inductor. The most important waveform: a 0 V / V_in square wave with ringing on the edges. It reveals PCB parasitics, determines EMI, and shows the state of both transistors at once.

4. **I_L** (purple) - inductor current, measured through a shunt resistor in series with L1 (the board has none, so it has to be added). Triangular shape: rises while Q1 is ON and falls while Q2 is ON. The average value corresponds to V_out = V_in × D.

## EMI (Electromagnetic Interference)

EMI is electromagnetic interference: unintentionally emitted energy that interferes with other devices or with the circuit itself. In a converter the main source is the steep edges of V_SW, which cause emission in the 20–100 MHz band. At higher switching frequencies (200–300 kHz) the interference covers a wider spectrum.

## Course notes

### Project grading

The project consists of two parts, each with a separate report:
- **a)** Antenna simulation (MATLAB)
- **b)** PCB and measurements

### Midterm test

- Held in the **second-to-last class**
- Two parts (matching the project parts)
- Graded on the **sum of points** from both tests; each does not have to be passed separately

## Project status

Stable / low activity.

## License

MIT - see [LICENSE](LICENSE).
