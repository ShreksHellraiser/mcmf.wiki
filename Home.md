
# About
Minecraft Mainframes is a mod for Minecraft which adds modular computers implementing the [UXN virtual machine](https://wiki.xxiivv.com/site/uxn.html).

Specs:
* 64kB of RAM
* Up to 64k banks of 64kB each (Max in-mod TBD)
* 4 (custom RGB) color screens + mouse support


# Getting Started
Place down a computer and right click it to open the UI. Inside is a beet slot, this is where the CPU goes. The CPU tier effects how many instructions the computer can execute each tick, even a vanilla beetroot can be used as a low-tier CPU.

Next you'll want to get some code to execute, for now you'll need to assemble this outside the game. Place down a ROM flasher, in the UI you'll see a slot on the right. Place an SROM item in the slot, then drag&drop your assembled ROM file onto the Minecraft window. Take your flashed SROM and place it into the computer.

Finally you'll need to attach the devices appropriate for the program you're running. UXN has a standard VM configuration of devices called [Varvara](https://wiki.xxiivv.com/site/varvara.html), when you place down a device and right click it, there is a grid of buttons. By clicking these buttons you can change which device number that device will be attached to, allowing for any configuration of devices you could dream of. Any Varvara compatible device will default to its Varvara slot, making the default quick and easy to setup.

A standard Varvara configuration is:
|Address|Device|
|---|---|
|00|System (this is fixed)|
|10|Console (Serial Device)|
|20|Screen (this is non-configurable)|
|30|Audio (NYI)|
|40|Audio Ch2|
|50|Audio Ch3|
|60|Audio Ch4|
|70||
|80|Controller (part of Screen)|
|90|Mouse (part of Screen)|
|a0|File|
|b0|File|
|c0|Datetime|
|d0||
|e0||
|f0||


TLDR: Computer, beetroot (or CPU), SROM into rom flasher and drag&drop the assembled ROM file, SROM into computer. Attach devices with device cable, turn on computer.