# Semiconductor datasheets

Datasheets for the TIE Fighter lighting project. Downloaded December 28, 2026. Manufacturer PDFs are preserved unchanged.

**Current bench design: Rev B.** The PIC16F18313-I/SN is the selected eight-pin controller for three wing-chase groups and one cannon driver. Use the [Rev B schematic and BOM](../Tech49-TIE-Lighting-RevB-Schematic-and-BOM.pdf) and [Rev B CSV parts list](../Tech49-TIE-Lighting-RevB-BOM.csv) for new wiring. Rev A files and its original PIC10F322 datasheet are retained as historical references. The circuit is not yet hardware tested; firmware, the KiCad project and PCB remain pending.

| BOM / selected part | Purpose | Datasheet | Source |
| --- | --- | --- | --- |
| PIC16F18313-I/SN | Selected eight-pin controller | [PIC16F18313/18323](PIC16F18313-PIC16F18323-DS40001799F.pdf) | [Microchip](https://ww1.microchip.com/downloads/en/DeviceDoc/40001799F.pdf) |
| PIC10F322T-I/OT | Original Rev A six-pin PIC (reference) | [PIC10F320-PIC10F322-DS40001585E.pdf](PIC10F320-PIC10F322-DS40001585E.pdf) | [Original PDF](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/PIC10%28L%29F320-322-Data-Sheet-40001585E.pdf) |
| MCP1703AT-3302E/CB | 3.3 V regulator | [MCP1703A-DS20005122B.pdf](MCP1703A-DS20005122B.pdf) | [Original PDF](https://ww1.microchip.com/downloads/en/DeviceDoc/20005122B.pdf) |
| 2N3904BU | NPN LED driver transistors | [2N3904BU-MMBT3904-PZT3904-onsemi.pdf](2N3904BU-MMBT3904-PZT3904-onsemi.pdf) | [Original PDF](https://www.onsemi.com/download/data-sheet/pdf/pzt3904-d.pdf) |
| 1N5817-TP | Series protection Schottky diode | [1N5817-1N5819-DO41-MCC.pdf](1N5817-1N5819-DO41-MCC.pdf) | [Original PDF](https://www.mccsemi.com/pdf/Products/1N5817-1N5819%28DO-41%29.pdf) |
| APT2012LSECK/J3-PRV | Red engine / cockpit LED | [APT2012LSECK-J3-PRV-Red-LED.pdf](APT2012LSECK-J3-PRV-Red-LED.pdf) | [Original PDF](https://www.kingbrightusa.com/images/catalog/spec/apt2012lseck-j3-prv.pdf) |
| CTL0805FWH1T-CT | White wing LED option | [CTL0805FWH1T-White-LED-Venkel.pdf](CTL0805FWH1T-White-LED-Venkel.pdf) | [Original PDF](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/5554/CTL0805FWH1T.pdf) |
| APT2012LZGCK | Green cannon LED | [APT2012LZGCK-Green-LED.pdf](APT2012LZGCK-Green-LED.pdf) | [Original PDF](https://www.kingbrightusa.com/images/catalog/spec/apt2012lzgck.pdf) |
| APT2012LSYCK/J3-PRV | Yellow wing LED option | [APT2012LSYCK-J3-PRV-Yellow-LED.pdf](APT2012LSYCK-J3-PRV-Yellow-LED.pdf) | [Original PDF](https://www.kingbrightusa.com/images/catalog/spec/apt2012lsyck-j3-prv.pdf) |

The 2N3904 family document explicitly lists the 2N3904BU ordering code. MCC packaging/finish suffixes are covered by its ordering information. The Venkel white LED datasheet uses the base part number CTL0805FWH1T; the BOM ordering code includes the cut-tape suffix -CT.

Optional white and yellow wing LED datasheets are both included. Final wing color, current settings and quantities will be established in the revised design. Passive components, batteries, switches, holders and connectors are outside this datasheet collection.

## Rechargeable Rev D additions

- [BQ25185-SLUSF65B.pdf](BQ25185-SLUSF65B.pdf) — [TI source](https://www.ti.com/lit/ds/symlink/bq25185.pdf), charger and power-path IC U201.
- [TPS61099-SLVSD88M.pdf](TPS61099-SLVSD88M.pdf) — [TI source](https://www.ti.com/lit/ds/symlink/tps61099.pdf), boost IC U202.

Both copies were downloaded December 28, 2026. See the [rechargeable design](../hardware/rechargeable/README.md) for selected variants, pin assignments and preliminary status.
