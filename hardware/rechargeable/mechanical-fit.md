# Rear power-board fit assessment — Rev D-P0

December 28, 2026. This is a mechanical feasibility study, not a finished cavity or revised PCB. No STL, schematic, board, or BOM was changed by this study. Proposed J202 solder pads and a 0.8 mm PCB have **not yet been implemented**; the published board remains 1.6 mm thick with the original vertical JST header.

**Conclusion:** The 25 x 20 mm power board has plausible plan area beside the engine bay, but the current assembly will not fit fully enclosed in the existing approximately 5 mm body section. Removing the vertical battery connector and selecting a thin PCB help. The present USB socket needs a local housing extension, an open mounting arrangement, or a different connector solution.

![Rear thickness map and height budgets](mechanical-fit.png)

## Measured source geometry

Original `models/original/body top (1).stl.stl` and `body bottom (1).stl.stl`, at the original millimeter scale used by this project. The local STL byte hashes match their current Git objects:

- Top: `f0242e78e99d19de09892c66c139331dc1651fa9`.
- Bottom: `0abb0f83ba68f9bd97f0627815b6f9bb6906f9e9`.
- The current power PCB matches Git object `7889482d61b046b70e4713ddf675b533c8aca5e6`.

The two flat Z=0 mating faces were aligned, X centered on the body, and bottom-half Y reversed to align nose and rear. Both body footprints span approximately 109.626 x 85.395 mm. Heights were projected onto a 0.25 mm XY grid by barycentric interpolation of STL triangles; the sum of the two outer surface heights gives the assembled thickness. This is a sampled surface-envelope check, not exact Boolean cavity modeling or a structural analysis. Mirrored X details do not affect the general thickness conclusion; final registration must use actual assembly datums and features.

For the two illustrative 25 x 20 mm rectangles, lateral X = -42 to -17 mm and +17 to +42 mm, Y = 46 to 66 mm rearward from the nose:

| Result | Negative-X rectangle | Positive-X rectangle |
| --- | --- | --- |
| Samples within both body projections | 100% | 100% |
| Minimum total solid thickness | 4.0 mm | 4.0 mm |
| Maximum total solid thickness | 5.6 mm | 4.8 mm |
| General flat panel thickness | about 4.8 mm | about 4.8 mm |

Each flat panel is generally 2.4 mm per half, with local engraved/recessed features around 2.0 mm per half. Thus Hylan's approximately 5 mm measurement is consistent with the STL. These rectangles show possible bare-board plan locations; they do not reserve the extra rim, wire exits, screw bosses, or USB access. Allow approximately 0.3–0.5 mm XY clearance per side as a starting print-fit target, then check the enlarged pocket and remaining rim.

## Component heights and planning budgets

- Current PCB thickness in the actual `.kicad_pcb`: **1.6 mm**. Proposed alternative: **0.8 mm**, with connector-region mechanical support.
- J201 USB4105: manufacturer specifies **3.31 mm profile above the PCB**. Its through-hole shell stakes and underside solder also require clearance. [GCT product page](https://gct.co/connector/usb4105), [manufacturer drawing](https://gct.co/files/drawings/usb4105.pdf).
- J202 vertical JST-PH battery header: approximately **6 mm housing height above PCB**, before considering its mated harness and wire bend. It cannot fit here. Replace with battery-positive and ground solder pads; retain the pack's connector remotely with a mating pigtail if desired. No soldering directly to pouch tabs. [JST PH drawing](https://www.jst.com/wp-content/uploads/2021/09/ePH.pdf).
- L201 74404024022: **1.2 mm maximum height**. [Wurth drawing](https://www.we-online.com/components/products/datasheet/74404024022.pdf).
- Selected 10 uF 0805 capacitors C203–C206: use **1.45 mm maximum body height** for this study. [TI reference BOM identifying the exact TDK part and height](https://www.ti.com/lit/df/tidm749a/tidm749a.pdf). The final complete component envelope must be verified from exact ordered parts, solder joints and vendor models.

The following budgets assume single-sided component placement, two nominal **0.8 mm plastic skins** and **0.5 mm total assembly allowance** (solder/underside clearance/top clearance). They are planning values, not production tolerances or proof of strength.

| Region after removing J202 | PCB | Component height | Skins + allowance | Required outside thickness |
| --- | ---: | ---: | ---: | ---: |
| Ordinary component area | 1.6 mm | 1.45 mm | 2.1 mm | **5.15 mm** |
| Ordinary component area | 0.8 mm | 1.45 mm | 2.1 mm | **4.35 mm** |
| USB socket area | 1.6 mm | 3.31 mm | 2.1 mm | **7.01 mm** |
| USB socket area | 0.8 mm | 3.31 mm | 2.1 mm | **6.21 mm** |

The thinner PCB makes the ordinary component area plausible in the 4.8 mm panel, but **local 4.0 mm recesses still need attention**. Either move tall parts away from those details, provide a small local cover extension, or qualify lower-height parts. Moving 0603 resistors to 0402 does not solve the USB socket height.

For a thin-board design, a **roughly 6.5 mm total local housing thickness** around the USB region is a reasonable starting target. This adds about 1.7 mm to a typical 4.8 mm panel, or about 2.5 mm over a 4.0 mm recess. For the current 1.6 mm PCB, start around **7–7.5 mm total**. Final pocket depth depends on which face carries the cover, retaining features and actual plug geometry.

## USB access and retention matter as much as height

The current placement is a draft, not a mechanically located rear charging port. With the illustrative positive-X rectangle, mapping the existing J201 position onto the model puts its front face around X=23 mm, Y=65.5 mm, while the hull rear at that X is around Y=77.75 mm. The socket would be approximately **12 mm inboard**. A plug cannot be assumed to reach through an ordinary small opening; the molded cable grip needs clearance too.

Therefore the USB socket must be deliberately moved/rotated toward an accessible hull edge, paired with a reshaped board/pocket, or put on a small externally accessible pod. Merely hollowing a rectangular cavity and drilling a USB-shaped slit is insufficient. Leave space for the actual chosen cable's overmold and finger access. A flush/near-flush socket and shallow gray removable underside equipment cover are a practical direction consistent with the ship's appearance.

Support the PCB close to the socket and provide case retention against USB insertion/removal forces. Do not rely on the 0.8 mm board, solder joints, wires or a friction-fit pocket alone to take that load. Provide a retention ledge/cover and wire strain relief. Charger thermal layout and temperature testing remain required in the enclosed plastic body.

## Recommended next design revision

1. Keep U202 and the regulated 5 V supply as Hylan selected.
2. Replace J202 with two labeled solder pads; route wires flat along the board into a strain-relieved channel. Keep a disconnectable battery pigtail in the cockpit if useful for service.
3. Use a 0.8 mm power PCB only with proper mechanical support near USB.
4. Co-design the port location, board outline and rear/underside pocket. Use a small gray raised equipment cover to supply the missing height instead of thinning the whole rear skin aggressively.
5. Check all clearances with the actual battery, cable and assembled board, then print a small rear-bay fit coupon before modifying/reprinting the complete ship.

This study does not establish fit for the separate 30 x 25 mm controller board, does not modify the original STLs, and does not release either PCB for fabrication.
