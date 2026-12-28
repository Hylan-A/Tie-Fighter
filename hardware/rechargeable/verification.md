# Rev D-P0 validation record

KiCad CLI 10.0.8, December 28, 2026.

| Check | Controller | USB power |
| --- | --- | --- |
| Native schematic pages | 3 | 2 |
| Schematic ERC violations | 0 | 0 |
| Placed footprints | 59 | 20 |
| Outline | 30 x 25mm | 25 x 20mm |
| Placement / copper-clearance violations | 0 | 0 |
| Schematic/PCB parity issues | 0 | 0 |
| Unconnected items (unrouted boards) | 96 | 47 |

An independent netlist check verifies all 13 intended power-board functional nets, every LED anode/resistor/pad connection, and all five controller driver channels. Every numbered PCB pad was checked against the exported KiCad XML netlist. Unused USB contacts and charger status outputs are explicitly marked unconnected.

Pin assignments were checked against the TI BQ25185 pin table and the TPS61099 DRV (not YFF) pin table. Charger settings are 18k ILIM/VSET for 4.2V/500mA and 2k ISET for 150mA, with the six-hour safety timer noted. No physical circuit test or firmware validation has been performed.

The five schematic pages and two placement PDFs were rendered for review. These are placement drafts, not routed/fabrication-released PCBs. Capacitor DC-bias margin, inductor footprint, USB hole clearance, charger thermal-ground layout and switch-mode power routing remain release checks.
