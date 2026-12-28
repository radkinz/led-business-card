# LED business card

A PCB business card with LEDs, made in KiCad 10. Work in progress.

## Done

- USB-C connector (J1) with 5.1k CC pull-downs (R1, R2)
- USB ESD protection (U1, USBLC6-2SC6)

## To do

- [ ] Pick a footprint for J1
- [ ] Add a PWR_FLAG on GND (and VBUS if needed) to clear the one ERC error
- [ ] Add the LEDs and whatever drives them
- [ ] Lay out the PCB (the board file is still empty)

Open `led_card.kicad_pro` to start.
