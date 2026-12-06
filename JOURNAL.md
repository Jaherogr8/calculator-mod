# JOURNAL

## before

already soldered test connector cables to the board, found out how the display image is being transmitted.

## Dez 5 - 1 hour

* Fixed issue with display not working.
* Found out, that the display cables don't get disconnected from ground when powered off so chip cant easily function next to controller.

![beginning state](journalImages/2026-12-05.jpg)

**Plan for next time:** test what happens to the ti (Texas Instruments -> calculator) on boot. Afterwards, cut the display connections from the chip.

## Dez 6 - 3 hours

* Explained an issue with stuttering signals due to analyzer not intendedly powering it.
* Recorded changing symbols at the top of the display and initial commands on power up.
* Identified the display controller to be an UC1609
* Cut all 10 display lines between chip and test pin to steer them with the Controller.

![cut display lines](journalImages/2026-12-06.jpg)

**Plan for next time:** connect the controller to the display and output something.