# Project: Deep Sleep and push buttons
This project is aiming at having a stand-alone unit without physical external connection (for instance USB-charger).
It will have a front-panel with push-buttons that when pushed will be using MQTT to transmit the button status (and unit voltage) before going back to Deep Sleep.

This may be a solution for a small light switch panel or a open/close detector....

My current setup consist of four units:

* Wemos D1 Mini
* Wemos D1 battery backup
* Switch-panel
* LiPo battery

The Wemos parts are the standard _D1 Mini_ based on ESP8266 and the _battery backup_ with the USB- and PH-2 connector.

**The main circuit:**

![Schematics in picture folder](https://github.com/ralmaas/ESP8266/blob/master/pictures/schematics.png)
Note: The USB-connector on the left hand side is used to "illustrate" the Wemos D1 LiPo module (did not have a KiCad module..)

**Quick explanation:**

"Normal Open" push-buttons will generate a 3V3 level through the diode toward the C1 capacitor when pushed.
This pulse will then trigger the MOSFET and give a short reset-pulse to the Wemos D1.
The capacitor will ensure that the processor just receives a short reset pulse when a button is pressed.

The schematics show a small template for expanding to more switches using just an additional switch/diode and resistor per extension.

Here is a screenshot from the scope:
![rigol](https://github.com/ralmaas/ESP8266/blob/master/pictures/23092019_DeepSleepDrain_txt.jpg)
The yellow line is the input to the reset pin.
R1 was 15k during this test causing a reset-pulse of some 2 ms causing the ESP8266 to _escape_ Deep Sleep...

**Note:** D3 and D4 (that is: GPIO0 and GPIO2) can not be used in this setup as they are required to be "HIGH" during boot.

## MQTT
A small code sample is included to show a possible usage.

This is a sample of the output from the MQTT-server:
 *	TEST/sleeper/status Starting
 *	TEST/sleeper/buttonA 0
 *	TEST/sleeper/buttonB 1
 *	TEST/sleeper/voltage  4.01

**Result:**
Using the components "as is" I get a sleep current of just below 1 mA.

Using a 1200mAh LiPo battery this will provide a standby of around 50 days. Will have to make some "real life" tests to determine a more accurate "life-span" before charging is required.

Anyway, since the voltage is reported on the MQTT-channel, I can generate a warning for recharging using either Node-RED or Home Assistant.

The main problem with the relative high sleep current is caused by the boost converter on the LiPo module boosting the voltage to 5V. This is then regulated down to 3V3 on the processor board.

An improved solution could be to make a LiPo-module providing 3V3 to the processor board. This could be achieved designing a board using for instance the ISL85403 buck/boost chip ? 

# What next ?
Set up an automation in Home Assistant to perform "something" when a button is pressed...

You could also include a sensor (for instance temperature and humidity) and change the DeepSleep command from 
`ESP.deepSleep(0); `
to
`ESP.deepSleep(3600000000); `
will force the module to wake up once every hour to report the sensor status.

## Circuit Board
Design a small PCB where the two Wemos units are mounted on the back side and the push buttons on the front. Could also contain a battery holder for an 18650 battery of some 4000 mAh...

![PCB](https://github.com/ralmaas/ESP8266/blob/master/pictures/pcb-design.png)