# Printing the enclosure
There are three parts to the enclosure:
* [enclosure.stl](https://github.com/hgroover/hubitat-arduino-relay/blob/master/enclosure.stl?raw=true) - this is basically a flat board you can screw the arduino Uno + Ethernet shield to along with the relay module board. Currently sized for a SainSmart 4-relay module. Use US #4 machine screws with corresponding hex nuts, 3/4 inch and 1-1/4 inch for the relay module and Arduino stack respectively.
* [enclosure-top.stl](https://github.com/hgroover/hubitat-arduino-relay/blob/master/enclosure-top.stl?raw=true) - this is the top shell. It is secured to the "enclosure" (flat board) using the retainer clip and one of the screws protruding from the bottom. On the top it provides a hole through which a zip-tie can be threaded to hang the unit (more on hanging vs. mounting below)
* [retainer-clip.stl](https://github.com/hgroover/hubitat-arduino-relay/blob/master/retainer-clip.stl?raw=true) - this is a retainer clip which holds the top and bottom together.

The flat board (enclosure.stl) and retainer clip are the quickest to print. They should be printable on a 6" (115x120x120) 3D printer. You can slice them as usual. Either ABS or PLA should work.

The top "box" part will take the longest to print (6-9 hours). If you have problems getting the bottoms of prints to stay flat (usually because of bed adhesion or feed settings) it should still fit and the retainer clip will hold it in place

# Assembly
1. Mount the relay board and Arduino stack to the flat board. Do not tighten the screws too much as this will cause warping. Leave the nut off the one screw that will be used to secure the retaining clip.
2. Connect all wires to the terminal blocks on the relay board. Note the symbol for normally open and normally closed.
3. Connect all jumper wires from the relay module to the Ethernet shield as follows: VCC ->  5V, GND ->  GND, IN1 ->  D6, IN2 ->  D7, IN3 ->  D8, IN4 ->  D9
4. Put the smaller hole in the retainer clip over the bottom of the 1-1/4 inch #4 machine screw protruding through the bottom, and slide the top of the retainer clip over the top of the enclosure lid. Secure the retainer clip at the bottom using a hex nut. There should be room to insert a long shaft small philips screwdriver through the top of the retainer clip over the corresponding hole in the top of the box. Do not over-tighten.
5. Put a large blob of hot glue over each hex nut on the bottom. These will be subject to a lot of vibration as the garage door opener is operated repeatedly.

# Installation of assembled unit
1. Connect relay wires to the switch points on the garage door opener.  Do not connect to any 24V terminal (which is only used to supply power to the wall switch or beam sensor).
2. Connect the USB-B connector to the Arduino board.
3. Connect Ethernet to the Ethernet shield.
4. Plug the USB cable into the USB power supply and plug in the USB power supply
5. Thread a long (12" plus) ziptie through the top hole in the retaining clip and the corresponding hole in the top of the box. It can exit through the large visibility slot for viewing status LEDs.

Mounting by hanging from a ziptie seems to be a good way to isolate the unit from the shock of repeated vibration from a chain-drive garage door opener.

![Overview of installation](https://github.com/hgroover/hubitat-arduino-relay/raw/master/wiki/arduino-relay-overview.jpg?raw=true)

# Testing
To test, use the Qt RelayControlTest application. A momentary push (either 250ms or 500ms) should act the same as a press on the garage door wall button.