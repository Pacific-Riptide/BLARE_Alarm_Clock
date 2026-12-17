---
title: "BLARE Alarm Clock"
github: "BLARE_Alarm_Clock"
description: "An alarm clock with controls to change the time, alarms, etc."
created_at: "2026-03-20"
total_time: "6h"
---

# December 8, 2026: Completed BLARE Schematic Wiring and PCB Footprint Assigning
<!-- fabricate:entry 5539 -->

Spent around 2 hours learning the KiCad workflow from scratch and wiring the entire schematic for my BLARE alarm clock. I started out trying to wire a switch-and-diode matrix, ran into some trouble getting net labels to snap cleanly and keeping overlapping pin names straight, and eventually switched to wiring my four Cherry MX switches (SW1–SW4) directly to D0–D3 and GND for a cleaner layout. From there, I wired the 8-pin header (J1) for the TFT display (SCL, SDA, RST, DC, CS, BL, +3.3V, and GND), connected the piezo buzzer (BZ1) to D7, added four M3 mounting holes (H1–H4), and placed no-connect flags on all the unused XIAO ESP32-C3 pins. Finally, I assigned all of the PCB footprints and started importing the design into the PCB Editor, running into a footprint pad mismatch on the XIAO right at the end that I fixed by switching to the SMD footprint. I started placement and routing, but I think there is much more to do.
![](https://fabricate.hackclub-assets.com/3e7e287562fa281b11ca678b2b93cea6827f193d2f158f8b2ec803536a4f5c3b/image-png/Screenshot%202026-12-08%20234012.png)
![](https://fabricate.hackclub-assets.com/5f06b2819feaabb6656297abe56ffc0b396b5bc3d1fb4fe2e9d72b9c9b7102a6/image-png/BLARE%20PCB%20Design%20Day%201.png)

**Total time spent: 2h**

# December 17, 2026: Fully Routed the PCB, as well as starting the model.
<!-- fabricate:entry 6702 -->

I fully routed the PCB after organizing the components, but this took very long due to me constantly messing up layers and different pins. After this, I designed the PCB and exported all the files after running the full DRC, and I had to fix a few errors after the DRC. I also created my Onshape document and imported the needed parts.

![](https://fabricate.hackclub-assets.com/af4ea649549e79de49c48e0d4c85db648489dec4710c893b465164e1cda7e46d/image-png/Screenshot%202026-12-17%20at%203.02.44%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/ee66b0cc511755f83aac4a651a4c27f6cf237b47e27ab90dd0c479facdddd499/image-png/Screenshot%202026-12-17%20at%203.02.13%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/7cd982c14b5221d4780a165ff65d19239ccd83a53b69b0cd083d6d98f5d58e9d/image-png/Screenshot%202026-12-17%20at%203.01.59%E2%80%AFPM.png)

**Total time spent: 4h**
