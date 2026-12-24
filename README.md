# NodeMCU DevKit

A development kit for the NodeMCU firmware: an ESP8266 Wi-Fi module, a USB to serial bridge and two rows of pins on one small board. Plug in a USB cable and flash it without any extra hardware, just like an Arduino.

This repository holds two versions of the board.

| Folder | Board | Made with |
| --- | --- | --- |
| [KiCad](KiCad) | V0.9C (2026): USB-C, ESP-12F, CH340C | KiCad 10 |
| [Altium](Altium) | V0.9 (2014): the original, micro USB | Altium Designer |

V0.9C has been checked in software only. **Nobody has built one yet.**

![V0.9C board](KiCad/images/board-angle.jpg)

## Pin map

V0.9C keeps the V0.9 pin order and the 27.94 mm (1.1 in) row spacing.

![Pin map](Documents/NODEMCU-DEVKIT-INSTRUCTION-EN.png)

The original drawing calls all six RSV pins "not connected". On both boards the RSV pin next to A0 is in fact the ESP8266's bare analog input. V0.9C prints it as **ADC**, and it takes 1.0 V at most. Use A0 for 0 to 3.2 V.

## Folders

- `KiCad/`: the new schematic, board, gerbers and parts list. Start with its [README](KiCad/README.md).
- `Altium/`: the original project, its schematic pictures, parts list, logo files and gerber sets V1 to V5, all unchanged.
- `Eagle/`: the V0.9 board as an Eagle library part.
- `Documents/`: pin maps, datasheets and a photo of V0.9.
- `Drivers/`: CH341SER drivers, which cover both the CH340G and the CH340C.
- `Images/`: logo artwork.

## The original V0.9

![V0.9 board](Documents/NodeMCU_DEVKIT_V0.9.png)

![V0.9 schematic](Altium/Documents/NODEMCU_DEVKIT_SCH.png)

The NodeMCU team's own follow-up to V0.9 is [NodeMCU DEVKIT V1.0](https://github.com/nodemcu/nodemcu-devkit-v1.0).

## Licence

MIT, see [LICENSE](LICENSE). The original design is by the NodeMCU team.
