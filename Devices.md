UXN uses a modular system of devices, the computer has 16 available device ports which devices can be inserted into. The [Varvara](https://wiki.xxiivv.com/site/varvara.html) spec includes a suggested configuration of devices.

This mod however does not force you to use the varvara standard layout, instead devices can be arbitrarily attached at whichever device port you want, and in whatever quantity you want.

## Serial
`|10 @Console/vector $2 &read $5 &type $1 &write $1 &error $1`

This implements the Varvara standard [Console](https://wiki.xxiivv.com/site/varvara.html#console) device with some special behaviors for arguments (see TODO). Writing to the `Serial/write` port will send one byte of data to the connected serial peer, this peer can be another Serial device connected to another computer for networking, a Serial terminal for user I/O, or an Infuser for crafting. It's also relatively simple to mod in new serial peers (see TODO). When this device receives bytes from a connected serial peer it will queue the `Serial/vector*` vector.

### Arguments
Some programs are designed to take console based arguments. This mod supports this via "argument mode," there is a switch in the computer GUI to enable it.

While "argument mode" is enabled and the computer is freshly booted it will search for a Serial device mounted at the standard Varvara location (0x10), if found it will send this sequence (`\0\n\nARGS?>\5`) of characters. For automation, look for the `\5` (ENQuire ASCII character).

When in this state the Serial device awaits a newline terminated string of arguments, once it receives a newline the arguments are parsed out, queued as key vectors on the computer, and the computers execution is resumed.

## Screen
This implements the Varvara standard [Screen](https://wiki.xxiivv.com/site/varvara.html#screen), [Controller](https://wiki.xxiivv.com/site/varvara.html#controller) (no _controller_ support yet), and [Mouse](https://wiki.xxiivv.com/site/varvara.html#mouse) devices, at the fixed Varvara locations. Due to a limitation the Screen device does not have its vector queued at a consistent 60Hz, instead it has three vector bursts queued at a rate of 20Hz (tied to game tick rate).

## Datetime
This implements the Varvara standard [Datetime](https://wiki.xxiivv.com/site/varvara.html#datetime) device.

## Redstone
|Port|Function|Port|Function|
|---|---|---|---|
|.0|vector*|.8||
|.1||.9||
|.2|front|.a||
|.3|right|.b||
|.4|left|.c||
|.5|down|.d||
|.6||.e||
|.7|divider|.f||

`|90 @Redstone &vector $2 &front $1 &right $1 &left $1 &down $1 &pad $1 &divider $1`

This device allows the UXN computer to receive and send redstone signals in the Minecraft world. This is Minecraft's vanilla system for logic. You can read from a direction to see the current redstone level on that side, and write to it to change the redstone level. When `Redstone/divider` == 0 the `Redstone/vector` gets queued whenever the input state changes. Otherwise, `Redstone/divider` will act as a tick divider: for instance 1 results in `Redstone/vector*` being evaluated every tick, while 2 results in it being evaluated every *other* tick. Where a tick is Minecraft's ticks, which happen at a rate of 20Hz. This is slightly different from Redstone ticks, which occur at half the rate (10Hz). Updating redstone at a rate faster than that is unreliable.

## Multiplexer
|Port|Function|Port|Function|
|---|-------|---|---|
|.0|device  |.8||
|.1|data*   |.9|device4|
|.2|        |.a|data4*|
|.3|device2 |.b||
|.4|data2*  |.c|device5|
|.5|        |.d|data5*|
|.6|device3 |.e||
|.7|data3*  |.f||

This is an experimental device which allows you to chain and control up to 15 additional devices in a single device slot. You can then chain these to control an additional 15 devices each. There's no real limit other than your patience in writing the code. Here is an example routine to write to a remote device.

```
|f0 @Mux &device $1 &data $2 &device2 $1 &data2 $2 &device3 $1 &data3 $2 &device4 $1 &data4 $2 &device5 $1 &data5 $2 

@write-remote (data dev -- )
  .Mux/device DEO
  .Mux/data DEO
  JMP2r
```
Basically you can write a 'remote' address to the `device` byte, then read or write up to a word from the corresponding `data` port.

## Flasher
This is a utility device, the main purpose is to facilitate drag&drop flashing of ROMs. That being said, it 'implements' (see TODO for technical info) the Varvara standard [File](https://wiki.xxiivv.com/site/varvara.html#file) device. However it is only one 'slot' wide, for applications which make use of the file device in port `0x0b`, attach a second flasher or another File device.

This implements a single-file filesystem. For example you attach this device at port `0x0a`, you will see a single directory, `/rom_a/`. If you have a flashed rom inserted, then inside this directory you will find a file with the same name as the flashed ROM. You can open and read this file like normal, if you *write* to a file with a different name, then this file will be **deleted** and replaced with the new file under the new name.

Other directories provided by other File devices will not affect these single file devices. But if your data is important, make sure to keep backups!