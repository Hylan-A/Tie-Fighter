# Selected rechargeable battery and purchasing links

Recorded December 28, 2026. Selected direction: replace the two CR2032 cells with one protected LiPo pack and USB charging; retain the PIC lighting controller.

## Battery selected for the rechargeable design

- **Adafruit product 1578 — Lithium Ion Polymer Battery, 3.7 V 500 mAh**
- Permanent product link: https://www.adafruit.com/product/1578
- Cart URL supplied by Hylan: https://www.adafruit.com/shopping_cart
- The cart URL depends on the browser/account session and does not preserve or share its contents by itself. The product link above identifies the selected item.
- Listed pack dimensions: **36 x 29 x 4.75 mm**, plus cable and connector space.
- Nominal energy: approximately 1.85 Wh.
- Includes protection circuitry and a two-pin JST-PH connector with lead. Verify actual polarity and pack dimensions before wiring or finalizing the pocket.
- Screenshot price: **USD 7.95** for one battery, excluding tax and shipping; price is a reference rather than a guaranteed quote.
- Charge with an appropriate single-cell 4.2 V CC/CV charger; pack protection is not a substitute for the charger.

## Agreed mechanical and operating arrangement

- Battery pocket in the cockpit body, with clearance and a removable access cover.
- PIC lighting controller on the left side of the rear bay; target **30 x 25 mm**.
- Separate USB charging/power board on the right side of the rear bay; center engine bay remains available for lighting.
- Wire channels in the mating faces connect battery, charger and controller.
- USB supplies the desk display and charges the battery; battery supplies the ceiling-hung display when unplugged.
- Charger requires power-path management so the lighting load is separate from battery charge termination.
- Manual switch turns the lighting load off while USB charging remains available.

The Rev C coin-cell power circuitry is historical for this new direction. The rechargeable draft is now available in [rechargeable/README.md](rechargeable/README.md); do not substitute this battery into the old coin-cell wiring without that revision. The suggested charger in the shopping-cart sidebar has not been selected for this design.
