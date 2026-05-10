# Orca Hana

![Orca Hana board render](images/orca_hana_render.png)

Orca Hana is a compact PIC18(L)F45K50-based module board
designed for DIY electronics and embedded system projects.

The project focuses on:

- simplicity
- learnability
- open hardware
- practical embedded development

## Philosophy

All FCG design files are intended to be open and shareable.
You are free to use, modify, and build upon the project, including commercial use.
Please keep attribution to Funcoolgarage (FCG) and the Orca Hana project.

## License

Open-source hardware project by FuncoolGarage.

## Features

- PIC18(L)F45K50 MCU
- USB Type-C interface
- UART and ICSP headers
- 3.3V / 5V operation
- MPLAB X and XC8 support
- KiCad project files included

## Current Status: Rev. B Prototype

- Prototype assembled
- ICSP and ICD functionality verified
- GPIO and UART testing completed
- USB functionality verified using the Microchip MLA HID_CUSTOM firmware with XC8 v2.50 (C90)
- Current development is focused on migration to XC8 v3.x and C99-based firmware

## Firmware

Firmware development is maintained in a separate repository.


## Repository Structure

/bom
Bill of Materials including manufacturer part numbers
and DigiKey ordering information.

/gerbers
Manufacturing files for PCB fabrication.

/images
Board renders, photos, and documentation images.

/schematic
KiCad schematic source files and exported PDFs.