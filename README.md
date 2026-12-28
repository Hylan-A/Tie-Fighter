# Tech 49 Lab - TIE Fighter Lighting Kit

Lighting electronics for a 3-D printed TIE Advanced model.

## Current bench design - Rev B

- [Schematic, pin connections, bench procedure and BOM (PDF)](Tech49-TIE-Lighting-RevB-Schematic-and-BOM.pdf)
- [Parts list with DigiKey links (CSV)](Tech49-TIE-Lighting-RevB-BOM.csv)
- [Semiconductor datasheets and original source links](datasheets/README.md)
- [Original assembly and separate STL model parts](models/original)

Rev B uses a PIC16F18313-I/SN, four transistor drivers, twelve wing LEDs in three synchronized front-to-back groups, paired green cannon bursts, and steady red engine/cockpit lighting. Yellow (590 nm) is the starting wing color; white remains an optional bench choice.

This is a proposed bench circuit, not a hardware-validated product. Firmware, the editable KiCad schematic and PCB, final mechanical dimensions, and modified model STLs remain pending. Check brightness, timing and coin-cell performance before finalizing the board and print cavities.

## Earlier revision

[Rev A schematic and BOM](Tech49-TIE-Lighting-RevA-Schematic-and-BOM.pdf) and [Rev A CSV](Tech49-TIE-Lighting-RevA-BOM.csv) are preserved for reference. They use the original six-pin controller and two wing strobes and should not be used for new Rev B wiring.
