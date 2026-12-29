# microSD Pmod Card for Arty A7

A small microSD card PCB for the Arty A7 FPGA board, designed in KiCad. It plugs into a Pmod port and brings out all six SD lines, so the FPGA can read the card in 4-bit SD mode and not only in SPI mode. I designed it for my final project, to load the network weights into the FPGA faster than over UART.

<img src="images/PCB_Layout.png" alt="PCB layout, top layer in red and bottom layer in blue" width="700">

Full schematic: [Diploma_Project_SD.pdf](Diploma_Project_SD.pdf)

## Specifications

| Parameter | Value |
|---|---|
| Host board | Digilent Arty A7 (Pmod port) |
| PCB | 4 layers, 30 × 17 mm |
| Card socket | Hirose DM3AT-SF-PEJM5, push-push, with card detect |
| Bus | 4-bit SD or SPI |
| Power | 3.3 V from the Pmod |
| Components | 11 |

## Assembled PCB

The board after SMT assembly, before soldering the Pmod header.

| Top side | Bottom side |
|---|---|
| <img src="images/PCB_top.png" alt="Assembled PCB, top side" width="350"> | <img src="images/PCB_buttom.png" alt="Assembled PCB, bottom side" width="350"> |

## PCB Layout

| Layer | Use |
|---|---|
| Top | SD lines, ground pour |
| Inner 1 | Solid ground plane |
| Inner 2 | 3.3 V plane |
| Bottom | SD lines, ground and 3.3 V pours |

The SD lines run as 0.2 mm traces on the two outer layers, and the 3.3 V feeds run as 0.6 mm traces. Stitching vias around the board tie the outer ground pours to the inner ground plane.

Keep-out areas under the microSD socket match the Hirose drawing. No copper, vias or parts are placed there.

The socket and the Pmod header are on the top side. The six pull-ups are split between the two sides, next to the socket, and all three capacitors are on the bottom.

## Hardware Design

### Pmod pinout

| Pmod pin | Signal | SPI mode |
|---|---|---|
| 1 | Not connected | |
| 2 | DAT0 | MISO |
| 3 | CMD | MOSI |
| 4 | DAT2 | |
| 7 | CD (card detect) | |
| 8 | DAT1 | |
| 9 | CLK | SCK |
| 10 | DAT3 | CS |
| 5, 11 | GND | |
| 6, 12 | 3.3 V | |

This pinout is not the same as Digilent's Pmod MicroSD, so its pin constraints do not carry over.

### Pull-ups and power

CMD and DAT0 to DAT3 have 20 kΩ pull-ups to 3.3 V. CLK has none. The card-detect switch pulls CD low when a card is in the socket, against its own 20 kΩ pull-up.

The card runs directly from the Pmod 3.3 V supply. A 22 µF capacitor sits next to the Pmod header, and 1 µF and 100 nF capacitors sit under the card socket.

## 3D View

| Top side | Bottom side |
|---|---|
| <img src="images/PCB_3D_Top.png" alt="Top side, 3D view" width="350"> | <img src="images/PCB_3D_Bottom.png" alt="Bottom side, 3D view" width="350"> |

## License

© 2026 Michael Kochubey. All rights reserved.

The schematic and PCB layout are my own design. They are shared here for viewing only. Copying them, modifying them or using them in other designs needs my written permission.
