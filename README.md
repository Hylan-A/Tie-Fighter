# Tech 49 Lab - TIE Fighter Lighting Kit

Lighting electronics for a 3-D printed TIE Advanced model.

## Current design — Rev C-P1, KiCad 10 draft

- [Download complete KiCad draft ZIP](Tech49-TIE-KiCad-Preliminary.zip)
- [Project instructions, pin map and wiring](hardware/README.md)
- [Controller schematic PDF](hardware/controller/Tech49-TIE-Lighting-Schematic.pdf)
- [Battery-board schematic PDF](hardware/battery/Tech49-TIE-Battery-Schematic.pdf)
- [Bench wiring update PDF](hardware/Tech49-TIE-Lighting-RevC-Bench-Update.pdf)
- [Updated bench BOM](hardware/Tech49-TIE-Lighting-RevC-Bench-BOM.csv) and [PCB draft BOM](hardware/Tech49-TIE-Lighting-RevC-PCB-BOM.csv)
- [Semiconductor reference collection](datasheets/README.md)
- [Original STL model files](models/original)

PIC16F18313-I/SN controls three wing chase groups, paired green cannons and a shared PWM channel for the two red engine LEDs. Cockpit red remains steady. **17 LEDs total, no extra engine LEDs.** Two separate boards: controller and series coin-cell holders, linked with two wires.

The controller schematic now has three pages with connected wires: power/PIC, wing drivers, and lighting effects. The battery schematic shows the wired series-cell circuit. Both schematics pass ERC. The controller PCB is a placed, unrouted draft; the battery PCB is routed and passes DRC, subject to actual-holder fit verification. Mechanical fit and firmware remain pending. No board is released for fabrication.

## Historical references

[Rev B bench PDF](Tech49-TIE-Lighting-RevB-Schematic-and-BOM.pdf) and [Rev B BOM](Tech49-TIE-Lighting-RevB-BOM.csv) predate the engine PWM change. [Rev A PDF](Tech49-TIE-Lighting-RevA-Schematic-and-BOM.pdf) and [Rev A BOM](Tech49-TIE-Lighting-RevA-BOM.csv) use the earlier six-pin PIC. Use the Rev C-P1 KiCad projects for new work.
