# Tech 49 Lab — TIE Fighter Lighting Kit

## Current design: rechargeable Rev D-P0 / KiCad 10

Protected **Adafruit 1578, 500mAh LiPo** in the cockpit; **30 x 25mm PIC controller** in the left rear bay; **25 x 20mm USB-C charger/power board** in the right rear bay. USB powers the desk display and charges the pack; unplugging transfers the lights to battery. The manual lighting switch leaves USB charging available.

- [Download the rechargeable KiCad ZIP](Tech49-TIE-Rechargeable-RevD-Preliminary.zip)
- [Design instructions and complete wiring](hardware/rechargeable/README.md)
- [Combined review PDF: notes, schematics and placements](hardware/rechargeable/Tech49-TIE-Rechargeable-RevD-Review.pdf)
- [Controller schematic PDF](hardware/rechargeable/controller/Tech49-TIE-Lighting-Schematic.pdf)
- [USB power schematic PDF](hardware/rechargeable/power/Tech49-TIE-USB-Power-Schematic.pdf)
- [Combined draft BOM](hardware/rechargeable/Tech49-TIE-Rechargeable-RevD-BOM.csv)
- [Selected battery product/cart links](hardware/purchasing.md)
- [Semiconductor references](datasheets/README.md)
- [Original STL files](models/original)

**Open the projects under `hardware/rechargeable/controller` and `hardware/rechargeable/power`.** Both schematics pass ERC. Both boards are compact, unrouted placement drafts with zero schematic-parity mismatches; routing, mechanical fit and bench validation remain required. No fabrication-ready Gerbers or modified STLs are included.

PIC16F18313, five driver channels and 17 LEDs are retained: two red engines fade together, cockpit red is steady, twelve yellow wing lights chase in three stages, two green cannons burst together. Bluetooth and solar remain future options.

## Historical coin-cell design

[Rev C-P1 KiCad projects and documentation](hardware/README.md) and [original KiCad ZIP](Tech49-TIE-KiCad-Preliminary.zip) use two series CR2032 cells and precede the rechargeable supply. Do not mix their power wiring/resistor values with Rev D. Rev A/B PDFs and BOMs remain in the root for reference.
