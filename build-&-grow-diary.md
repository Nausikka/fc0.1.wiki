**27 January 2018** - planted seeds of Lettuce. Used coco coir as medium. Nutrition Canna A&B: A 20ml in 5L of water, B 20ml in 5L of water.


**Observation notes**

Reducing the level of water as it the medium seem to be soak
Watering only one per day seems to be enough for now. 
Air pump is turned on one (sometime twice) per day for 5 min. One air stone is in the main nutrition container, the other one is in the tray with plants.
**Lamp**

Not using yet although did some testing and seems to work. 
To make sure it's working properly I need to do testing during the weekend and mount a camera inside and connect to Raspberry PI to check remotely.
The other option is to add light sensor which should give me different values when the light on/off. For this I would need to connect the arduino to wifi which 
..

**1st February** - seed started sprouting

**12th Feb** - added 2L of clean water to reservoir. Turning the air pump every morning for cca 5 minute. Turning the pump on for 5 min every other day. Can see the roots coming from the pots.

**20th Feb** - added 1L of clean water.

Turning on air pump every morning and evening.
Fixed the issue with clicking (on/off) of the pump. The problem was in the code, specifically in the library. At the end using http://rinkydinkelectronics.com/library.php?id=73 . 
Next steps is to control the air pump. The plan is to add it to the relay with lamp. Just need to get the box with two independent switches. Currently the switches for lamp are connected together.
UPDATE: The problem was in the power supplier. Instead of 9V I am using 12V. Seems to be working OK.

**24th Feb** - added 1L of clean water.

**7th March**- reconnecting the power switch box which was used for the lamp only. Now because I want to add air-pump separately controlled by arduino I had to rewire the switch box. Previously the two switch ports were dependent on each other. I found two single switches and laser cut the lid to fit the box. The drawings are in on github in CAD folder > relay box-double switch.dxf

**8th March** - I have connected all three devices: AIR pump, WATER pump and LAMP. The issues with the arduino switching on/off started again and arduino was getting very hot. I tried to use UNO to see if the problem is in the MEGA, but it was the same - VERY HOT. 

So with MEGA when everything is connected 12V and USB works for a while, then things starts  going on and off...and MEGA IS VERY HOT.
With the same setup when I disconnected the USB the LCD display went **light** things went again crazy....and MEGA IS HOT.
With UNO I didn't connected LCD. All three devices were running on continuously but the UNO WAS VERY HOT. So I disconnected it concerned it would burn.

**9th March** - Back in MS with Marco trying to figure out what is the problem. After doing multiple tests with Voltage we found out that it's the current which Arduino can't supply as 4relays are taking 480mA plus the LCD.
12 V Power Supply: I = 2 / (12-5) = 2 / 7 = 285mA too low. That's why the LCD was getting lighter as the voltage was slowly dropping. 
Currently I am using 7V power supply which can take up to 1A current. We had to do some rewiring as we couldn't find the correct power supplier with right plug but a little bit of soldering did the trick. At this point everything is working well.
Very Good article about power suppliers for arduino: 
https://www.open-electronics.org/the-power-of-arduino-this-unknown/
Nice description on how relay works http://www.circuitbasics.com/setting-up-a-5v-relay-on-the-arduino/.  

**10th March** - I have cleaned the container and trowed away the lettuce as it wasn't doing very well. I had to thin it more as too many seeds were in one pot, but additionally the plants didn't have much strength in the stem. And the nutrition was needed to change (I think). So I cleaned the container with little bleach, rinsed it with clean water. Then added 20ml of Canna A to 5L of water and 20ml of Canna B to 5L of water and mixed it. Then I planted cucumbers, tomatos, broccoli and aubergine. The arduino setup is:
LAMP form 7am - 6pm
WATER PUMP at 8:10am for 1 minute (no need adding more water as the coco coir medium can hold the water quite well. I have adjusted the level of the water in the tray do avoid the medium being too wet. Especially at this point were only seeds are there, they don't need that much water).
AIR PUMP - running for 10 minutes at 8am, 2pm and 7pm. (it's important the roots are having enough air so they don't rotten - I haven't experienced it myself though).

**21 March** Prvy jarny den :)
It works! So far no issues with electronics. However, this time is the plants which don't seem to cooperate. Only tomatos started sprouting. The rest is still in 'seeds' state. I think issue could be that the growing medium is too wet. At some point the top plastic pot holder fell into the tray so the seeds were having too much water and I've noticed a little condensation on the walls of the box. So the next improvement will be to fix the plastic pot holder on the tray. And potentially introduce simple ventilation system to give more air in. 

Back to wifi module. Managed to get ESP8266 module from AI-thinker running. Generally it should be easy process to get this working. There are good instructions online https://www.hackster.io/Aritro/getting-started-with-esp-nodemcu-using-arduinoide-aa7267 . 
The part I was struggling was that my Mac couldn't recognise the port and the CP2102 driver from  http://en.doit.am/ didn't work. For me this driver from silicon lab worked: https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers.
To find out whether mac had recognised the driver go to "system profiler" to USB section.


Here is the json file I added to Now for the Arduino IDE:
Go to Arduino IDE preferences (File/Preferences) and in the "Settings" tab go to the
"Additional Boards Manager URLs:" field and enter
 
**March 25th**
Added 1800ml of water (had only 900ml bottle). Plants are coming, tomatoes shoot up like crazy and cucumber is nicely opening, surprisingly broccoli is coming too. The only plant which doesn't seem to come is aubergine. I am playing a bit with the water level in top tray to make sure the pots are not too wet. 

**April 13th**
After coming back from holiday the plants has grown a lot. So today I have replanted them in the bigger pots with soil. The big tomato has slightly yellow marks on them, this might be due too warm temperature. I've noticed the water is evaporating much slower and there is a condensation in the box (even the cardboard paper is getting wet), so I am going to add small fan (project for this weekend :)
I have planted new seeds I brought from home: courgette (Cucurbita pepo) and cauliflower (Brassica Oleracea).

**3rd May**
Courgette was replanting outside. It has been growing really fast and big. Cauliflower is very weak and doesn't seem to be surviving, not sure where is the problem. If the seeds should be planted deeper, or they just shoot of too quickly. 
I planted water melon. All nine pots. Still same nutrition ratio (5l water + 20ml CannaA, 5l water +20ml CannaB, Let the thing running and went off for hiking and backpacking.

**8th May**
Got back yesterday. Things doesn't seem to grow yet. Flatmate said she had some problems with electricity so she turned it off from the main power. Switched it on this morning, light is on, but didn't check the air. Will do tomorrow morning. 