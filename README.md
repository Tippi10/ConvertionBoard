# Drone Avionics Board – Raspberry Pi CM4 IO Board

Altium Designer project for the avionics control board of a drone guidance, navigation and control (GNC) system. Designed at the **NYCU Advanced Rocket Research Center (ARRC)**, Jun 2024 – Jan 2025, supervised by Prof. Jong-Shinn Wu.

## What the board does

- Carries a **Raspberry Pi Compute Module 4** as the flight computer
- Generates PWM outputs through a **PCA9685** 16-channel PWM driver over **I²C**
- Connects the altimeter, battery management system (BMS) and GPS/IMU/RTK sensor board
- Breaks out **12 test points** for bring-up and debugging

## My role

- Learned Altium in one summer and built the component library, schematic and PCB layout
- Ran ERC/DRC and peer-checked every connection before soldering
- Validated power and boot, flashed Linux to the eMMC and set up data acquisition

## Files

| File | Contents |
| --- | --- |
| `ConvertionBoard.PrjPcb` | Altium project |
| `ConvertionBoard.SchDoc` | Schematic |
| `ConvertionBoard.PcbDoc` | PCB layout |
| `ConvertionBoard.SchLib` / `ConvertionBoard.PcbLib` | Component libraries |
| `Project Outputs for ConvertionBoard/` | Generated outputs and reports |

Open `ConvertionBoard.PrjPcb` in Altium Designer, or upload the files to the free [Altium 365 Viewer](https://www.altium.com/viewer/) to browse them in a web browser.
