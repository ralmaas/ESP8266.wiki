# Project: Deep Sleep and push buttons
Stand alone ESP8266 - only running on battery

This may be a solution for a small light switch panel or a open/close detector....

My current setup consist of three units:

* Wemos D1 Mini
* Wemos D1 battery backup
* Switch-panel
The Wemos parts are the standard D1 Mini based on ESP8266 and the battery backup with the USB- and PH-2 connector.

The main circuit:

![Schematics in picture folder](https://github.com/ralmaas/ESP8266/blob/master/pictures/schematics.png)

Quick explanation:

Normal open push-buttons will generate a 3V3 level through the diode toward the C1 capasitor when pushed.
This pulse will then trigger the MOSFET and give a short reset-pulse to the Wemos D1

Here is a screenshot from the scope:
![rigol](https://github.com/ralmaas/ESP8266/blob/master/pictures/23092019_DeepSleepDrain_txt.jpg)
The yellow line is the input to the reset pi.
