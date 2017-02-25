Writing an Operating System from scratch is difficult, especially when it is on real Hardware.
On real Hardware, there are very little debugging tools and it is hard to know when something goes wrong. 
Therefore, the most important thing is that a programmer realizes the fastest path to a Hello World program. 
A Hello World program at its simplest provides output to the programmer.
The fastest this program is created the faster a person can debug their broken programs.

The Operating System is responsible for all Inputs/Outputs (IO) of the system.
This means that we (as the OS writers) are responsible for getting pixels written to the screen, getting characters written out to a serial port, and getting sound to arrive out of a speaker.
It is difficult to write hardware drivers and it is more difficult to debug hardware drivers. 
This becomes even more difficult when the hardware drivers are responsible for providing the IO that the programmer uses to debug. 
The simplest IO device on the Rbpi2 are the two LEDs attached to the board. We will start by programming these in order to get the simplest Hello World program working.

# Memory Mapped IO (MMIO)

In a 32 byte addressing system, memory goes from ``0x00000000`` to ``0xFFFFFFFF``.
Most of these addresses are available for an OS to store and retrieve values, but some addresses are hardwired such that they are attached to another device.
We call these MMIO addresses because they interact with Input and Output of the system and they are mapped to an address in main memory. Reading and Writing to MMIO can have variously different effects such as turning on the screen, reading the battery level, sending a packet out of the Ethernet port, etc. 

All of the IOs on a System on a Chip (SoC) are known as peripherals. 
What each MMIO address does is located in a peripheral document and this is released for individual SoCs by the company that created the chip.
The [Raspberry Pi](https://www.raspberrypi.org/wp-content/uploads/2012/02/BCM2835-ARM-Peripherals.pdf) and [Raspberry Pi 2](https://www.raspberrypi.org/wp-content/uploads/2012/02/BCM2835-ARM-Peripherals.pdf) Peripherals were released by the company [Broadcom](https://www.broadcom.com/) and are available for anyone to look at.
