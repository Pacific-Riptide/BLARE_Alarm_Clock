---
title: "BLARE Alarm Clock"
github: "BLARE_Alarm_Clock"
description: "An alarm clock with controls to change the time, alarms, etc."
created_at: "2026-03-20"
total_time: "2h"
---

# December 8, 2026: Completed BLARE Schematic Wiring and PCB Footprint Assigning
<!-- fabricate:entry 5539 -->

Spent around 2 hours learning the KiCad workflow from scratch and wiring the entire schematic for my BLARE alarm clock. I started out trying to wire a switch-and-diode matrix, ran into some trouble getting net labels to snap cleanly and keeping overlapping pin names straight, and eventually switched to wiring my four Cherry MX switches (SW1–SW4) directly to D0–D3 and GND for a cleaner layout. From there, I wired the 8-pin header (J1) for the TFT display (SCL, SDA, RST, DC, CS, BL, +3.3V, and GND), connected the piezo buzzer (BZ1) to D7, added four M3 mounting holes (H1–H4), and placed no-connect flags on all the unused XIAO ESP32-C3 pins. Finally, I assigned all of the PCB footprints and started importing the design into the PCB Editor, running into a footprint pad mismatch on the XIAO right at the end that I fixed by switching to the SMD footprint. I started placement and routing, but I think there is much more to do.
![](https://fabricate.hackclub-assets.com/3e7e287562fa281b11ca678b2b93cea6827f193d2f158f8b2ec803536a4f5c3b/image-png/Screenshot%202026-12-08%20234012.png)
![](https://fabricate.hackclub-assets.com/5f06b2819feaabb6656297abe56ffc0b396b5bc3d1fb4fe2e9d72b9c9b7102a6/image-png/BLARE%20PCB%20Design%20Day%201.png)

**Total time spent: 2h**
