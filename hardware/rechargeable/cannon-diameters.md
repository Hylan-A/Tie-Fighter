# Original STL cannon diameters

Measured December 28, 2026, at original project scale in millimeters. No STL was modified.

Source: `models/original/body bottom (1).stl.stl`, Git blob `0abb0f83ba68f9bd97f0627815b6f9bb6906f9e9`. The pair is on the underside of the front cockpit in normal ship orientation.

The cannons are stepped/tapered, not a single constant diameter. Both sides agree to the reported precision.

| Section | Current diameter | At +10% diameter | At +15% diameter | At +25% diameter |
| --- | ---: | ---: | ---: | ---: |
| Circular mounting base | 2.45mm | 2.69mm | 2.82mm | 3.06mm |
| Main barrel collar | 2.32mm | 2.55mm | 2.66mm | 2.89mm |
| Intermediate section | 1.99mm | 2.18mm | 2.28mm | 2.48mm |
| Narrow front section before nose rounding | 1.78mm | 1.96mm | 2.05mm | 2.23mm |

**Final-build decision:** Hylan selected a 25% increase in barrel/housing diameter, superseding the earlier 10–15% proposal. The enlarged main collar would be about 2.89mm and the narrow front section about 2.23mm. Enlarge the optical aperture as well: start testing around 1.2mm, with final size dependent on front-rim thickness, printing and light output. This is a design target, not an applied STL edit.

Scaling columns are calculations for comparison, not applied edits. They do not imply that the mounting base should be enlarged; retaining its attachment and smoothly blending enlarged barrel surfaces remains a design option.

The nose rounds down further to a roughly **0.99mm end-face circle**. Therefore the original approximately1mm opening and the now-proposed larger aperture both require deliberate front-tip/recess modeling; the 1.78mm front-section measurement is not a guarantee of rim thickness at the very end face. LED package and carrier can remain hidden behind the aperture in the cockpit cavity.

## Measurement method

Binary STL coordinates were read directly. Circular mesh rings were isolated in planes normal to the Y-axis and fitted as circles in X/Z using72 vertices per ring, rather than estimating from a photo. Representative mesh-plane Y coordinates: base221.934189, collar223.528229, intermediate224.894547, front225.520767 and end-face225.919281mm. Axes are the original STL print coordinates, not display orientation. Cannon centers are approximately X69.51727 and81.68457mm, with Z14.44927mm.

Fitted diameters on the two sides respectively:

- Base:2.448664 /2.448662mm.
- Collar:2.315767 /2.315767mm.
- Intermediate:1.986288 /1.986287mm.
- Front section:1.783582 /1.783580mm.
- Rounded nose end-face:0.986561 /0.986563mm.

Maximum radial fitting residual was below0.000005mm for these sampled rings. This describes numerical agreement with the mesh only; it is not a manufacturing accuracy claim. Printed parts will differ with slicing, material and printer settings.

[Approved upright LED lighting concept](concepts/TIE-Advanced-Upright-Green-Cannon-LED-Concept.png).
