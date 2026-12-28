# C-P1 schematic redraw validation

Checked with KiCad CLI 10.0.8 on December 28, 2026.

| Check | Controller | Battery |
| --- | --- | --- |
| Schematic PDF pages | 3 | 1 |
| Electrical rule violations | 0 | 0 |
| Real component/pin net groups | 41 | 3 |
| Connectivity vs C-P0 | Identical | Identical |
| Board / schematic parity issues | 0 | 0 |
| PCB DRC violations excluding unfinished connections | 0 | 0 |
| Unconnected PCB items | 98 (unrouted placement) | 0 |

The comparison partitions every real component pin by connected net, independent of net names and drawing positions. Net names change where local nets move into hierarchical sheets. All component/pin partitions match C-P0, including the two individual engine current-limiting resistors and shared driver. New ground symbols are drawing annotations rather than fitted parts.

Original component UUIDs are retained. Footprint paths and net names are updated to match the hierarchy. Footprint positions, orientations, pad geometry and existing battery copper segments/via are preserved. The controller remains an unrouted placement draft; this redraw is not a board fabrication release.

All four schematic PDF pages were rendered for visual inspection. The main controller file opens both supporting sheets from the same directory.
