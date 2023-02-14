# Welcome to the Durin wiki!

## History of Project Durin:

### Version 1.0:
The original project Durin operated on an ESP8266-01 module, connected to an off the shelf RELAY module. 

<IMG ALT="V1 Esp8266-01 solution" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4649.JPG?raw=true" width=250>

This solution had two drawbacks. The first being that the device toggles the GPIO for the relay whenever the device undergoes a hard reset. This meant that if we are using the relay to trigger the garage door, it would open of it's own accord, anytime there was a power blip on the mains. Not something you want to have happen, if there is a brief power outage while you are away from the home. The solution to this was to solder a 470uf capacitor across the VCC & GND for the device. This allows the pin to fluctuate briefly during the ESP01's boot sequence, but not long enough to trigger the relay. 

The second drawback is that the ESP-01's have a very limited number of GPIO pins available. To attach a "door sensor" (magnetic switch) requires modification to the device, to access a gpio pin. You can see in this image, how I repurposed one of the Serial Port pins for use as a GPIO input. Small and fiddly.. but when combined with the additional capacitor, makes a viable solution.

<IMG ALT="V1: Esp8266-01 Modifications" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4950.JPG?raw=true" width=250>

The next step was to come up with a 5v supply to power the device. The simplest method on hand, was to grab an off the shelf 5v regulated supply board and an unregulated 12v wall wart that I had sitting around. The two board solution, were then attached to a scrap piece of wood, and placed into service. 

Not the most elegant solution, but functional.

<IMG ALT="V1: Esp8266-01 & Power Supply" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4684.JPG?raw=true" width=250>

### Version 2.0

With the version 1.0 proof of concept operational, it was time to turn my attention to make an enclosure for the device. I wasn't happy about the two board solution, and started considering a custom PCB when I stumbled across a commercial ESP-12 based relay solution. These boards were selling for $7-$15 across the web, and seemed to match my needs. 

<IMG ALT="V2: Esp8266-12 Relay Board" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4651.JPG?raw=true" width=250>

These boards have an integrate power supply (accepting 7-30v DC input), a relay, *and* a pre-wired INPUT pin for the garage door sensor. An ideal solution with one tiny caveat being that the optocoupler was expecting an isolated ground, and for our use we didn't have (or want) this. The solution is to tie pinH (isolated GND) to the board's GND, allowing the garage door switch to simply connect to pin F (5V) and pin G (Input). My hack to tie the two together, was to borrow the GND from PIN3 of the programming header, and connect it to the pin H screw down terminal. This meant that there was no soldering required (unless the programming header was not populated). This image shows the GND wire attached.

<IMG ALT="V2: GND wire" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4680.JPG?raw=true" width=250>

## The Enclosure

The enclosure was made using some thin walled plastic pipe/conduit. I cut three sections. The first being a little longer than the PCB, the second a short piece to act as a top, and the third roughly double the length of the tubes diameter. 

<IMG ALT="Enclosure: Conduit pieces on the Bandsaw" src="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4660.JPG?raw=true" width=250>

The third piece was then sliced lengthwise, heated with a heat gun, and then clamped flat to cool, creating a flat sheet, from which the end caps (discs) were traced and cut. 

<IMG ALT="Enclosure: End caps" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4661.JPG?raw=true" width=250>

These caps are attached to the ends of the cap and body using standard off the shelf CA glue. Note that the end piece of the "top" was slide to leave an opening, through which the wires will be run. 

<IMG ALT="Enclosure: Gluing End Pieces" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4664.JPG?raw=true" width=250>

The next step was to make a ring that is slightly smaller diameter than the inside dimension of the conduit. This would create a friction fit for the top, when pressing it together with the base. The easiest way was to put a piece of ABS (which is much thicker walled than the conduit) in the lathe, an turn down a section until the end cap would fit snugly. 

<IMG ALT="Enclosure: Turning the ABS ring" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4667.JPG?raw=true" width=250> 

Once the right diameter is achieved, cut off the end of the ABS making a ring which is then glued into the PVC conduit cap.

<IMG ALT="Enclosure: Gluing the ABS into the PVC](https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4668.JPG?raw=true" width=250>

A light sanding, and a couple of coats of spray paint make a very finished looking enclosure.

<IMG ALT="Enclosure: Finished" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4681.JPG?raw=true" width=250>

I used simple zip-ties to attach the enclosure to the frame holding the garage door opener. Two wires from the relay contacts (COMMON, and NO (Normally Open)) connect to garage door opener screw terminals for the 'door switch', allowing the relay to mirror the behaviour of pressing the garage door open button. The 5V and INPUT terminals, are connected to a magnetic reed switch which was attached to the door and door frame. This allows the ESP-12 to detect when then door is fully closed.

<IMG ALT="Enclosure:Installation" SRC="https://github.com/LabRat3K/Durin/blob/master/pics/IMG_4685.JPG?raw=true" width=250>
