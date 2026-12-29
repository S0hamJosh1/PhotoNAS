# G-Switch DC-S014A-D025-20A

Selected for PhotoNAS J401 and the ALITOVE 5 V / 15 A desktop adapter. LCSC part C7464928. Manufacturer-rated 20 A / 30 V, mating plug 5.5 mm OD x 2.5 mm ID; centre positive in this design.

Source: G-Switch drawing revision A0, 2023-02-01, [manufacturer drawing supplied by LCSC](https://datasheet.lcsc.com/datasheet/pdf/9a41499610b629779c3ead74c833054b.pdf). The manufacturer's [product page](https://www.dg-switch.com/dadianliuDCchazuo/3655.html) explicitly specifies a 5.5 x 2.5 mm mating plug. LCSC's 5.7 mm outside-contact attribute refers to the socket opening, not a 5.7 mm mating plug.

Footprint origin: centre of front product edge. Top PCB view, jack mouth faces +Y. Body spans X = -5 to +5 mm and Y = -10.5 to 0 mm. Rear centre contact extends to Y = -14.5 mm. Place the front edge at the intended board/enclosure opening; the Dwgs.User guide is not an Edge.Cuts line.

| Pad | Function | X (mm) | Y (mm) | Plated drill/slot (mm) | Copper pad (mm) |
|---|---|---:|---:|---|---|
| 1 | Centre / positive | 0 | -13.6 | Oval 2.1 x 2.3 | Oval 2.7 x 2.9 |
| 2 | Sleeve / GND | -4.875 | -7.6 | Oval 0.6 x 2.0 | Oval 1.2 x 2.6 |
| 3 | Sleeve / GND | +4.875 | -7.6 | Oval 0.6 x 2.0 | Oval 1.2 x 2.6 |
| 4 | Sleeve / GND | -4.875 | -3.2 | Oval 0.6 x 2.0 | Oval 1.2 x 2.6 |
| 5 | Sleeve / GND | +4.875 | -3.2 | Oval 0.6 x 2.0 | Oval 1.2 x 2.6 |

The 9.75 mm ground-tab spacing, 3.20/4.40/13.60 mm longitudinal dimensions, 0.60 x 2.00 mm ground slots, 2.10 x 2.30 mm centre slot and 0.30 mm annular rings follow the recommended PCB layout. The drawing's recommended-hole tolerance is +/-0.05 mm; verify the chosen board house's plated-slot tolerances. Pads 2-5 are four separate soldered current-return tabs, not unused switch contacts. There are no locating holes and no 3D model assigned.

KiCad loaded the footprint successfully; all pad centres and drill dimensions were checked and a combined copper/fabrication/silkscreen plot was inspected. This checks the library geometry, not production assembly or loaded connector performance. Before fabrication, confirm plug fit with an actual part; during bring-up, check voltage drop and temperature of the entire adapter-to-board path under load.


# LINK-PP LPJG0926HENL

Prepared for the user-selected experimental Ethernet U519 alternate; LCSC C22457393. The capacitor-only layout restoration retains the original U519 assignment, so this alternate footprint is currently unassigned. Local footprint `RJ45_LINK-PP_LPJG0926HENL` retains the pad/drill/body geometry of the Raspberry Pi CM5IO `TRJG0926HENL` footprint. All 20 plated pads and two 3.20 mm locating holes match the nominal recommended PCB layout in the [LINK-PP drawing](https://datasheet.lcsc.com/datasheet/pdf/7552303406281bb49415eef3754c6de8.pdf?productCode=C22457393). KiCad loaded the new footprint successfully and a programmatic comparison confirms identical pad geometry to the checked source.

Pairs: 1/2, 3/6, 7/8, 9/10. PHY centre taps: 4/5. Cable-side taps: 11–14. Green LED: 15 anode / 16 cathode. Yellow LED: 17 anode / 18 cathode. Shield: 19/20. The local symbol corrects the old symbol's reversed LED colour names; pin connections are preserved.

This is a manufacturer-specified Gigabit jack. Selection for the RTL8156BG experimental port does not establish 2.5G performance; validate the assembled link. See Hardware-review.md for the selected part and remaining electrical checks.
