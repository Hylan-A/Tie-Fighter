> Historical coin-cell design. The current rechargeable projects are in [rechargeable/README.md](rechargeable/README.md).

# TIE lighting: Rev C-P1 KiCad 10 draft

This revision implements the agreed **17 LEDs** with one red LED per engine. Both engine LEDs use one transistor channel and PWM: dim glow -> brighter -> dim glow. No extra engine LEDs, larger PIC, crystal or standalone flasher is added. The new Q5, R29 and R30 are needed to switch the original engine pair under PIC control. LED3/4 and R3/4 are intentionally absent to preserve existing reference numbers.

## Connected schematic pages (C-P1 redraw)

The controller is now a three-page conventional schematic with explicit wires, shared supply/return rails and junction dots. Page 1 shows the supply, PIC and programming header with wires to two hierarchical sheets. Double-click **WING CHASE** or **LIGHTING EFFECTS** in KiCad to open the complete resistor/LED/transistor wiring. Page 2 contains all twelve wing branches and three drivers; page 3 contains the two engine LEDs, cannon pair, cockpit LED and their drivers. The separate battery project also shows the two-cell series circuit with wires.

Keep `Tech49-TIE-Wings.kicad_sch` and `Tech49-TIE-Effects.kicad_sch` beside the main controller schematic. Extract the complete ZIP rather than copying only the root schematic. The combined controller PDF has all three pages.

The redraw preserves every component/pin connectivity group from C-P0: 41 controller nets and three battery nets. Components have the same UUIDs; the board associations follow components moved onto the new sheets. No parts or resistor values were added by this redraw. The board placement and battery copper routing are preserved. The circuit BOM remains Rev C; schematic presentation is C-P1.

## Open in KiCad

Extract the entire ZIP and keep this folder structure so project libraries resolve. Open these projects in KiCad 10:

| Project | Schematic | Board |
| --- | --- | --- |
| `controller/Tech49-TIE-Lighting.kicad_pro` | `controller/Tech49-TIE-Lighting.kicad_sch` | `controller/Tech49-TIE-Lighting.kicad_pcb` |
| `battery/Tech49-TIE-Battery.kicad_pro` | `battery/Tech49-TIE-Battery.kicad_sch` | `battery/Tech49-TIE-Battery.kicad_pcb` |

PDF copies are alongside each schematic. `Tech49.kicad_sym`, `Tech49.pretty` and each project’s library tables are included. Standard footprints reference the installed KiCad 10 libraries. Native files were generated and checked with KiCad CLI 10.0.8.

## Draft status

- **Controller:** 46 x 40 mm, 61 footprints placed, electrical nets assigned, **unrouted**. DRC has 98 expected unconnected items and no other reported violations. References are on F.Fab for assembly review; silkscreen is deliberately sparse. This is a placement starting point, not a finished small board.
- **Battery:** 64 x 30 mm, two BC2032-E2 holders and a two-wire output. Routed on two copper layers; DRC reports zero violations and zero unconnected items.
- Both schematic ERC reports contain zero violations. Board pad nets were independently compared with the KiCad-exported XML netlists. Both boards pass the schematic-parity comparison (zero mismatches). See [redraw validation](verification.md).
- Neither board is released for fabrication. Actual holder fit, board thickness (currently 1.6 mm), enclosure dimensions, wire strain relief and access are pending. No Gerbers or drill production package is supplied.
- Firmware is **not yet written or bench tested**. The draft provides the hardware connections for the requested behavior. Original STLs remain unchanged.

## PIC connections

| U1 lead | Function | External driver |
| --- | --- | --- |
| 1 | VDD, regulated 3.3 V | C3 and ICSP voltage sense |
| 2 / RA5 | Front wing stage | R20 -> Q1 |
| 3 / RA4 | Middle wing stage | R21 -> Q2 |
| 4 / RA3 | MCLR | R28 and ICSP pin 1 |
| 5 / RA2 | Rear wing stage | R22 -> Q3 |
| 6 / RA1 | Engine PWM and ICSP clock | R29 -> Q5 |
| 7 / RA0 | Cannon bursts and ICSP data | R23 -> Q4 |
| 8 | Ground | Common return |

PIC16F18313-I/SN uses all five output-capable GPIO. Configure internal oscillator, disable external oscillator and analog functions, initialize latches LOW before enabling outputs, and keep LVP enabled. Engine PWM can use firmware timing or a compatible peripheral configuration after firmware design. Programming activity may flash engines and cannons through their shared ICSP signals.

J1 ICSP pins: 1 MCLR, 2 target 3.3 V sense, 3 GND, 4 DAT, 5 CLK, 6 unused. PICkit Basic does not power the target. Power from the current-limited bench supply with cells removed; JP1 is normally shunted. Do not apply the battery rail to the PIC or ICSP voltage-sense pin.

## External wiring

Controller J2 connects to battery-board J1: pin 1 BAT+, pin 2 GND. Controller J3 connects to offboard SW1: pin 1 BAT+, pin 2 switched return; use the common and one throw of the slide switch. D1 cathode feeds VLED. JP1 joins +3V3_REG to +3V3_MCU.

Each LED uses its own pair of solder pads: pin 1 is its anode, supplied through its individual controller resistor; pin 2 is its cathode return. See [LED-connections.csv](LED-connections.csv) for every pad pair.

| LEDs | Controller connectors | Color / behavior | Current limit / return |
| --- | --- | --- | --- |
| LED1, LED2 | J101, J102 | Red engine pair; smooth synchronized fade | 6.8k each / Q5 |
| LED5 | J105 | Red cockpit, steady | 22k / GND |
| LED6–9 | J106–109 | Yellow front; LT, LB, RT, RB | 10k each / Q1 |
| LED10–13 | J110–113 | Yellow middle; LT, LB, RT, RB | 10k each / Q2 |
| LED14–17 | J114–117 | Yellow rear; LT, LB, RT, RB | 10k each / Q3 |
| LED18, LED19 | J118, J119 | Green cannon pair | 3.3k each / Q4 |

LT/LB/RT/RB mean left top/left bottom/right top/right bottom. White remains an optional wing substitution to evaluate on the bench. Each resistor remains individual even when cathodes share a driver.

## Bench changes and procurement

Use [Rev C bench BOM](Tech49-TIE-Lighting-RevC-Bench-BOM.csv) for a breadboard build and [PCB draft BOM](Tech49-TIE-Lighting-RevC-PCB-BOM.csv) for footprint review. Exact resistor/capacitor SMD procurement numbers are pending; the PCB BOM is not a finalized order cart. Rev A/B PDFs are historical and do not include the engine PWM modification.

The bench uses **2N3904BU (1 E, 2 B, 3 C)**. The PCB uses **MMBT3904 (1 B, 2 E, 3 C)**. Wire by the E/B/C function, not by copying package pin numbers. A bare MMBT3904 needs a breakout for breadboard use. The existing onsemi transistor-family PDF in `../datasheets` covers these parts.

D1 is axial 1N5817-TP on the bench, with its band toward VLED; the board uses BAT54LT1G (1 A, 3 K, 2 NC) for space. [Manufacturer BAT54LT1G datasheet](https://www.onsemi.com/download/data-sheet/pdf/bat54lt1-d.pdf). C4 retains the existing 47 uF radial bench part rather than adding an unselected compact capacitor; its 11 mm height needs mechanical review. C1/C2 use 0805 1 uF; C3 uses 0805 100 nF.

Engine current at full duty is approximately (5.7 - 1.8 - 0.1)/6800 = 0.56 mA per LED. A starting 20% PWM floor gives about 0.11 mA average per engine at dim. Try existing 15k resistors first if their brightness is enough. This is a proposed brightness range, not a measured requirement.

Requested initial behavior: wing front/middle/rear each 200 ms, then 400 ms off; paired cannons three 60 ms flashes separated by 100 ms, once per 4 s during a wing off window; engines smoothly fade over roughly 1.5 s without going fully dark. Timing and PWM frequency will be finalized on the bench. Two series coin cells increase voltage, not mAh capacity. Measure current, voltage sag and brightness before estimating run time.

## Battery footprint reference

[BC2032-E2 manufacturer drawing](reference/BC2032-E2-datasheet.pdf), [original source](https://www.batteryholders.com/uploads/parts/BC2032-E2/datasheets/BC2032-E2-datasheet.pdf). Draft contact spacing is 27.20 mm. Positive/negative plated slots use 1.0 x 4.3 mm and 1.0 x 2.5 mm drills, enlarged from drawing slots of 0.8 x 4.1 mm and 0.8 x 2.3 mm. Body envelope is approximately 28.96 x 23 mm, height 8.13 mm. Check actual parts, polarity and board thickness before committing a fabrication order; the custom drawing is not a vendor-validated footprint.

BT1 negative = GND; BT1 positive joins BT2 negative (SERIES_MID); BT2 positive = BAT+. No charging circuit is included.
