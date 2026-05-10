# Low-Frequency Audio Amplifier — OrCAD / PSpice

Class-A low-frequency audio amplifier I designed and simulated in OrCAD Capture CIS Lite
for my Bachelor's coursework in Electronics, Telecommunications and Information Technology
at UNSTPB.

The amplifier produces an output voltage proportional to the input signal — in short,
an audio voltage amplifier driving a 60 Ω load.

## Design specifications

| Parameter | Value |
|---|---|
| Input voltage (Vin) | 600 mV |
| Voltage gain (Av) | 10 |
| Load resistance (RL) | 60 Ω |
| Input impedance (Zin) | > 0.1 MΩ |
| Output impedance (Zout) | < 1.2 Ω |

## Block diagram

![Block diagram](Schema%20bloc/Capt%C4%83r%C4%83%20de%20ecran%202024-11-22%20164200.png)

## Schematic

The amplifier was captured in OrCAD Capture CIS Lite and simulated with PSpice.

![Schematic](Schematics/Imaginea%20schemei/Capt%C4%83r%C4%83%20de%20ecran%202024-11-22%20150529.png)

## Simulation results

### Transient analysis
600 mV sinusoidal input at the audio band, output amplified by a factor of 10.

![Transient response](Simulations/simulare%20transient.png)

### AC analysis — phase margin
Frequency response and phase margin verified across the audio frequency range.

![Phase margin](Simulations/margine%20de%20faza.png)

### Temperature sweep
Output behaviour checked across the operating temperature range to confirm the bias point
remains stable.

![Temperature sweep](Simulations/simulare%20temperatura.png)

## Repository contents

- `Schematics/` — OrCAD project files (`.dsn`, `.opj`) and PSpice simulation profiles
- `Simulations/` — exported simulation plots
- `Schema bloc/` — system block diagram
- `Proiect docs/` — full project report (Romanian)
- `Tema/` — original assignment brief
- `Data sheet/` — component datasheets used in the design

## Tools

OrCAD Capture CIS Lite for schematic capture, PSpice for DC, AC, transient
and temperature-sweep analyses.
