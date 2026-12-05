# HAS-200 Automated Manufacturing System

**Industrial Automation | PLC Programming | Rockwell Studio 5000**

![HAS-200 automated manufacturing system](HAS200.webp)

A team final project focused on ladder logic for the HAS-200 manufacturing system, including vacuum handling, pneumatic motion, conveyor control, sensors, and sequential process automation.

## Overview

The production routine coordinates actuator movement and transitions using discrete inputs, outputs, step bits, and timers. Its documented scope includes material transfer by vacuum head, box ejector positioning, conveyor control, a barcode stopper, reject-cylinder operation, and end-of-cycle handling.

## Production routine

The supplied **b_Production_Routine** in **Team07_Lab01** contains:

- 26 ladder logic rungs (numbered 0–25)
- 12 production step bits (`Prod_Step.0` through `Prod_Step.11`)
- 11 TON instances (`Reset_Timer[0]` through `Reset_Timer[10]`)
- OTL/OTU state control and sensor-based transitions

### Major operations

1. Initialize production with the start push button.
2. Turn off the vacuum and command box-ejector movement.
3. Position and actuate the vacuum head.
4. Rotate the vacuum head clockwise.
5. Transfer material to the conveyor and release the vacuum.
6. Move the vacuum head back toward the magazine.
7. Rotate the head counterclockwise.
8. Control conveyor operation and barcode stopping.
9. Operate the reject cylinder.
10. Complete the cycle using conveyor proximity feedback and clear selected states.

## Project files

- 📄 [View production ladder logic (Production.pdf)](Production.pdf) — five-page export of the 26-rung production routine.
- 🖼️ [View the HAS-200 equipment image (HAS200.webp)](HAS200.webp) — photograph of the manufacturing station, displayed above.

## Technical skills

- Rockwell Studio 5000 / Logix Designer
- PLC ladder diagram programming
- TON timer instructions
- XIC, XIO, OTE, OTL, and OTU
- Sequential control using step bits
- Digital I/O and position sensor feedback
- Pneumatic and vacuum actuation
- Conveyor operation and industrial automation

## Notes

This repository documents an academic **team** project. The exported routine demonstrates the programmed sequence; test outcomes and individual contributions should be documented separately.

**Important:** A few rung comments appear inconsistent with the actual output actions (including rungs 3, 18, and 25). Verify against the physical station before treating those comments as operational descriptions.

## Author

Danitza Jimenez · Team 07 · December 2026
