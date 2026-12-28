# TIE lighting — rechargeable Rev D-P0 / KiCad 10

Current design direction: **one protected Adafruit 1578 LiPo pack (500mAh), USB-C charging and a PIC lighting controller**. This replaces the two-CR2032 architecture. The latest projects are in this folder; the older `hardware/controller` and `hardware/battery` projects are historical coin-cell references.

## Open these projects

| Board | Project | Native schematic | PCB | Outline |
| --- | --- | --- | --- | --- |
| Left rear lighting controller | [Tech49-TIE-Lighting.kicad_pro](controller/Tech49-TIE-Lighting.kicad_pro) | [Tech49-TIE-Lighting.kicad_sch](controller/Tech49-TIE-Lighting.kicad_sch) | [Tech49-TIE-Lighting.kicad_pcb](controller/Tech49-TIE-Lighting.kicad_pcb) | **30 x 25mm** |
| Right rear USB charger/power board | [Tech49-TIE-USB-Power.kicad_pro](power/Tech49-TIE-USB-Power.kicad_pro) | [Tech49-TIE-USB-Power.kicad_sch](power/Tech49-TIE-USB-Power.kicad_sch) | [Tech49-TIE-USB-Power.kicad_pcb](power/Tech49-TIE-USB-Power.kicad_pcb) | **25 x 20mm** |

[Controller schematic PDF](controller/Tech49-TIE-Lighting-Schematic.pdf) has three connected pages. [USB power schematic PDF](power/Tech49-TIE-USB-Power-Schematic.pdf) has two connected pages. Each board has a placement PDF alongside its native PCB. [Combined review PDF](Tech49-TIE-Rechargeable-RevD-Review.pdf) includes notes, schematics and placements.

Extract the complete [project ZIP](../../Tech49-TIE-Rechargeable-RevD-Preliminary.zip) and keep the shared `Tech49.kicad_sym`, `Tech49.pretty` and supporting schematic pages in place. Standard footprints use the installed KiCad 10 libraries. In an existing clone, open `hardware/rechargeable/...` directly; no ZIP extraction is needed.

## What is complete / what remains

The two native schematics and compact PCB placements are created. Both schematics pass ERC; both PCB layouts match their schematics and have no reported placement/clearance violations. **Both boards are unrouted placement drafts**: 96 unconnected items on the controller and 47 on the power board are expected. They are not fabrication-ready. No production Gerber/drill package is supplied.

The switching-power routing, ground planes, charger thermal-pad connections/vias, capacitor effective-capacitance checks, inductor land-pattern verification, USB connector mechanical fit and bench tests remain required. The native files make those next steps reviewable. Firmware and modified model STLs are not part of this revision. No PCB has been physically tested.

The controller uses 0603 resistors and small capacitors, 0805 bulk capacitors, the existing SOIC-8 PIC, and SOT-23 transistors/LDO. The large 47uF radial capacitor is replaced by 10uF/25V ceramic C4. The permanent programming header becomes six 1.27mm-pitch solder/probe pads. JP1 is a normally fitted removable wire link on two probe pads. No 0402 passives were needed for this placement.

## Power behavior

USB-C 5V -> BQ25185 power-path charger -> SYS -> manual lighting switch -> TPS61099 boost -> regulated ~5.016V -> controller J2. The controller retains its 3.3V LDO for the PIC. SYS is regulated around 4.5V on USB and follows the battery when USB is removed.

- USB plugged in: USB supplies the lights and charges the pack. The charger separates system load from battery-charge termination.
- USB unplugged: automatic transfer to the battery powers the same lighting circuit.
- Lighting switch OFF: boost and lighting load are disconnected from SYS; USB charging remains available. The charger/protected pack still have small standby currents. Unplug the battery connector for service isolation.
- USB is **power-only, 5V**: use a supply rated at least 500mA. There is no USB-PD negotiation, data connection or programming over USB. CC1 and CC2 each have their own 5.1k pull-down. Data and SBU pins are intentionally unused.

## Charger configuration

U201 is **BQ25185DLHR**, WSON-10 with exposed pad. R203 = **18k, 1%**, selects **4.2V** battery regulation and **500mA** input limit. R204 = **2.00k, 1%** gives a **150mA maximum charge current** using 300 A-ohm / 2000 ohm. This is about 0.3C for the 500mAh pack. Charging current may reduce if an input, thermal or power-path limit is active.

The IC has a **six-hour safety timer**. The 150mA setting provides reasonable margin for a normal charge, approximately 4–5 hours from a discharged healthy pack; actual time and temperature must be measured. Do not reduce the input current to the 100mA setting without reassessing whether the 500mAh battery can complete its charge within the timer.

TH201 is a **Semitec 103AT-2**, 10k NTC at 25C, beta(25/85) 3435K. Attach it thermally to the pack surface using an electrically insulating method; do not puncture or modify the pouch. It connects through J205, separately from the two pack power wires. The selected Adafruit pack has no built-in temperature lead. There is no fitted fixed-resistor bypass. STAT1/STAT2 are unused; no separate charge indicator is included in this draft.

## Boost and current limits

U202 is **TPS61099DRVR**, adjustable WSON-6 with exposed pad. L201 = **2.2uH**, selected TI-recommended candidate **Wurth 74404024022**. R205 = **1.00M, 1%** and R206 = **249k, 1%** set VOUT = 1.0 x (1 + 1.00M/249k) = **5.016V nominal**. EN is tied to the switched input. C204 is 10uF at VIN; C205/C206 provide **20uF nominal total** at VOUT. Selected bulk capacitors are 0805 TDK 10uF/25V; verify effective capacitance at the actual DC voltage and meet TI layout requirements before release.

L201 currently uses a generic 2520 footprint. Its recommended land pattern must be checked against the Wurth drawing. The USB connector footprint has approximately 0.194mm locating-hole-to-pad clearance; the project minimum is **0.18mm**. Confirm the fabrication process supports this before production.

The regulated 5V rail replaces the earlier approximately 5.7V LED rail. Current-limiting resistors change to preserve approximately the original brightness targets:

| Load | Resistor | Initial peak/steady current assumption |
| --- | --- | --- |
| Engine LED1/2, red | R1/R2 = 5.6k | About 0.56mA each at full PWM duty |
| Cockpit LED5, red | R5 = 18k | About 0.18mA steady |
| Wing LED6–17, yellow | R6–17 = 8.2k | About 0.37mA each when active |
| Cannon LED18/19, green | R18/R19 = 2.49k | About 0.91mA each during a burst |

These calculations assume red Vf 1.8V, yellow Vf 1.85V, green Vf 2.65V and driver VCE 0.1V. Actual low-current Vf and brightness must be measured. Five drivers and all 17 offboard LEDs remain; no extra engine LEDs are added. Base resistors remain 10k, base pull-downs 100k and MCLR pull-up 10k. Bench 2N3904BU and PCB MMBT3904 have different pin numbering; wire by E/B/C function.

## Board-to-board and external wiring

| Connection | Pin 1 | Pin 2 | Destination / purpose |
| --- | --- | --- | --- |
| Power J202 | BAT+ | GND | Protected Adafruit 1578 battery; verify red/black polarity |
| Power J203 | LIGHT_5V | GND | Controller J2.1 / J2.2 |
| Power J204 | SYS | SYS_SW | Offboard SW201 common + one throw; neither terminal is ground |
| Power J205 | TS | GND | External battery NTC TH201, two wires |
| Controller J2 | VLED, regulated 5V | GND | Supply from power J203; not the raw LiPo |
| Controller J101/J102 | LED anode via R1/R2 | Q5 return | Two red engines, shared PWM |
| Controller J105 | LED anode via R5 | GND | Red cockpit |
| Controller J106–109 | LED anode via R6–9 | Q1 return | Front wings: LT / LB / RT / RB |
| Controller J110–113 | LED anode via R10–13 | Q2 return | Middle wings: LT / LB / RT / RB |
| Controller J114–117 | LED anode via R14–17 | Q3 return | Rear wings: LT / LB / RT / RB |
| Controller J118/J119 | LED anode via R18/R19 | Q4 return | Two green cannons |

PIC pin mapping is unchanged: 1 VDD, 2 front Q1, 3 middle Q2, 4 MCLR, 5 rear Q3, 6 engine Q5 / ICSPCLK, 7 cannon Q4 / ICSPDAT, 8 GND. J1 programming pads: 1 MCLR, 2 target 3.3V sense, 3 GND, 4 DAT, 5 CLK, 6 NC. PICkit Basic needs external target power. Fit JP1's wire link and verify 3.3V before programming. Firmware must use the internal oscillator, disable analog functions and keep LVP enabled.

## Model arrangement

The protected pack body is **36 x 29 x 4.75mm** before wire/connector clearance. It goes in a removable cockpit pocket. The user reports extra margin beyond the initial 30–35 x 35 x 10–15mm estimate; verify the actual interior before cutting the STL. Do not size the recess as an interference fit or clamp the pouch between printed halves.

Place the controller in the left rear bay and USB power board in the right rear bay, leaving the center engine bay available for lighting. Put USB access at the rear or underside edge. Provide channels in the mating faces for the two battery leads, two NTC leads, the 5V/GND interconnect, switch and LED wiring. Size the channels from measured insulated-wire/bundle diameter and leave strain relief at solder pads. The small JST battery connector remains accessible for replacement. Final recesses, covers, screws and mounting bosses await model fit checks.

## Procurement and bench validation

[Combined draft BOM](Tech49-TIE-Rechargeable-RevD-BOM.csv), [controller BOM](controller/Tech49-TIE-Lighting-RevD-BOM.csv), [power-board BOM](power/Tech49-TIE-USB-Power-RevD-BOM.csv). Suggested resistor/capacitor order codes are included; stock, packaging, effective capacitance and exact mounting dimensions require verification before ordering production quantities. PCB solder pads are not purchased connectors. The battery and external switch/thermistor are listed separately from PCB parts.

Start by testing the controller from a current-limited **5.0V** bench supply at J2 with the power board disconnected. Verify 3.3V and individual light channels. Evaluate the charger with a protected pack and NTC; confirm the 4.2V limit, approximately 150mA maximum charge current, correct termination with lights on/off and the six-hour timer margin. Verify boost output and ripple at light load, USB insertion/removal transfer, inrush and OFF leakage before final PCB routing/release. Never connect the USB 5V or raw battery to the PIC VDD/programmer-sense pin.

The previous **70–110 hours** runtime estimate remains only a planning range, not a test result. With a redesigned supply, battery current must be measured; dividing 500mAh by the old 6V input current is not valid. The pack nominal energy is 1.85Wh. At eight hours per day, the planning range corresponds to roughly 9–14 days, subject to brightness, firmware, conversion efficiency and usable capacity. Solar and Bluetooth remain future options.

## References

- [Selected battery and saved cart/product links](../purchasing.md); [Adafruit 1578](https://www.adafruit.com/product/1578).
- [BQ25185 datasheet copy](../../datasheets/BQ25185-SLUSF65B.pdf), [TI source](https://www.ti.com/lit/ds/symlink/bq25185.pdf): pin table p4, charge formula p12, ILIM/VSET map p16, TS p18, recommended components p21.
- [TPS61099 datasheet copy](../../datasheets/TPS61099-SLVSD88M.pdf), [TI source](https://www.ti.com/lit/ds/symlink/tps61099.pdf): DRV pin table p3, 5V application and feedback/inductor/capacitor selection pp14–16.
- [Semitec AT thermistors](https://www.semitec-global.com/products/thermistor_at/).
- [Wurth inductor drawing](https://www.we-online.com/components/products/datasheet/74404024022.pdf).
- TDK capacitor candidates: [2.2uF/16V 0603](https://product.tdk.com/en/search/capacitor/ceramic/mlcc/info?part_no=C1608X5R1C225K080AB), [2.2uF/25V 0805](https://product.tdk.com/en/search/capacitor/ceramic/mlcc/info?part_no=C2012X7R1E225K125AB), [10uF/25V 0805](https://product.tdk.com/en/search/capacitor/ceramic/mlcc/info?part_no=C2012X5R1E106K125AB).
