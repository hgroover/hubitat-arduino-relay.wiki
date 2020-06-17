# Hardware requirements and setup

## Basic wired Ethernet setup
Here is the most basic recipe for hardware required:
* Arduino Uno board ($20; knockoff boards go for $5 on Amazon)
* Arduino Ethernet shield ($20; knockoffs around $12 on Amazon)
* 5V relay module (around $8 to $12, depending on whether you get a single-relay module or multiple)
* At least 6 female to male jumper wires (DuPont connector used for Arduino)
* 3D printed enclosure (3 parts, stl files and FreeCAD source in this project). Some #4 (or metric equivalent) machine screws with nuts required for assembly and mounting boards)
* A 5V, 2A USB power supply
* USB A-B cable to power Arduino (do not use a 12V power supply through the barrel adapter)

Plus the obvious infrastructure:
* An available Ethernet connection
* An available power outlet (I have a power strip connected to the ceiling outlet that powers my garage door opener)

More recipes to be added, including support for wifi.

# Not Genuino?
Should you use only Genuine Arduino boards? Well, obviously yes; they will be better made to a more consistent quality standard, plus you'll be supporting open source hardware, which is a good thing. But if you are really budget-constrained, or if you think about keeping hardware tinkering accessible to people with lower income and available resources, it's good to support the cheap boards.

So when we talk about working with the Elegoo Uno or other knockoffs, it's not trying to undercut open-source hardware; it's just trying to keep this project accessible for all budgets.

# Technical issues
I've had a greenhouse controller and a few other projects using Arduino + relay modules. There are some issues I've run into repeatedly that lead me to suggest using a 5V USB power supply rated for 2 amps (these are fairly common) rather than the (generally recommended) 12V power supply through a barrel adapter.

This is the same reason why relay modules which are marketed as working with Raspberry Pi as well as Arduino do not, in fact, work with Raspberry Pi reliably (if at all). The relay modules draw a lot of current, between 60mA and 120mA *per relay* even when the relays are not activated. Running with a 12V power supply (which the Arduino converts to 5V internally) proved unreliable for me with anything other than high-quality Genuine Arduino boards. On cheaper knockoff boards, the internal converter would die eventually although the board would continue to work. The cheaper boards are simply not designed to handle that much current demand on the 5V side.

On the other hand, using at least a 2A 5 volt USB power supply (I would suggest not the cheapest brand as they often underperform) should pass through the current demand and work adequately with a 4-module relay board.
