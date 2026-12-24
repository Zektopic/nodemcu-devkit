# NodeMCU DevKit V0.9C, USB-C

A KiCad 10 redraw of the Altium V0.9 board. Open `nodemcu-devkit.kicad_pro`.

| | |
| --- | --- |
| Size | 31.4 x 47 mm, 3 mm rounded corners (V0.9 was 30.7 x 47 mm) |
| Layers | 2, 1.6 mm, 1 oz copper |
| Smallest track / gap / drill | 0.2 / 0.2 / 0.3 mm |
| Parts | all on the top side, smallest is 0402 as on V0.9 |

![Top](images/board-top.jpg)
![Bottom](images/board-bottom.jpg)
![Schematic](images/schematic.png)

## Files

- `nodemcu-devkit-schematic.pdf`: the schematic as a PDF
- `nodemcu-devkit.step`: 3D model of the assembled board
- `fabrication/nodemcu-devkit-v0.9C-gerbers.zip`: gerbers and drill files, ready to upload to a board maker
- `fabrication/nodemcu-devkit-bom.csv` and `nodemcu-devkit-positions.csv`: parts list and placement, for assembly
- `nodemcu-devkit.kicad_sym` and `nodemcu-devkit.pretty`: the two parts that differ from KiCad's own libraries. They are a CH340C whose V3 pin may be fed from 3.3 V, and a pin header without an outline over the labels.

## USB-C and PD chargers

CC1 and CC2 each have their own 5.1k resistor to ground. That is what tells a USB-C or PD charger that a device is there, so it switches on 5 V. The board has no PD controller and never asks for more, so it always gets 5 V, whatever the charger can do. USB-A to C cables work too.

## What changed from V0.9

| V0.9 | V0.9C | Why |
| --- | --- | --- |
| Micro USB | USB-C with 5.1k on CC1 and CC2 | Works with USB-C and PD chargers |
| No USB protection | USBLC6-2SC6 surge diode and a 0.75 A resettable fuse | Protects the board and your computer's port |
| 5V pin tied straight to USB | 5V pin after the diode | Powering the board from the 5V pin no longer pushes current back into USB. The pin now gives about 4.6 V when USB is the source. |
| 1N4007 diode | B5819W Schottky | Drops less voltage, which leaves the regulator more room |
| CH340G, crystal, two capacitors | CH340C on 3.3 V | No crystal needed, and it no longer sends 5 V levels to the ESP8266's 3.3 V RX pin |
| ESP-12 | ESP-12F | The current version. The six flash pins on its end are left unconnected. |
| 470 pF on reset | 100 nF | Holds reset a little longer, for computers that switch DTR and RTS one after the other |
| No reset button | RST button added | FLASH and USER are kept |
| 0 ohm resistor R3, not fitted | SLEEP solder pads with R3 at 470 ohm | Same purpose: joins GPIO16 to reset so the board can wake from deep sleep |
| Supply capacitors | 100 nF beside the ESP-12F added, 10 uF parts now 0805 | Steadier supply during Wi-Fi bursts |

Everything else was compared with the original Altium netlist and matches. Of the 30 header pins, only 5V connects differently.

Part names: VT1 and VT2 are now Q1 and Q2, LED1 is D3, S1 and S3 are SW1 and SW3, and U3 (USB) is J3. Other parts keep their V0.9 numbers.

## Limits

- **3V3 pins:** the regulator is rated for 500 mA, but its small package overheats before that. Plan on about 350 mA in total, ESP8266 included.
- **ADC pin:** 1.0 V at most. A0 takes up to 3.2 V.
- **Breadboards:** as on V0.9, the wide row spacing covers every hole of a standard breadboard.

## Checked, and not checked

KiCad's electrical check and design rule check both finish with no errors and no warnings, and the board matches the schematic. The gerber zip was read back with a separate program: outline, layers and hole counts are right.

Not checked, because no board has been built:

- power, flashing, Wi-Fi range and regulator temperature on real hardware
- waking from deep sleep through the SLEEP pads with 100 nF on reset
- the fit of your exact parts. Print the board at 1:1 and lay them on it, above all the USB-C socket (drawn for the GCT USB4105) and the buttons (Omron B3U-1000P).
- part rotation for assembly. Compare the board maker's preview with the top picture.
