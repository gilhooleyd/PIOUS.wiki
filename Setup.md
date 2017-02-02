# What do I have to do?

To run the OS on a Raspberry Pi, you need to:
 * Set up your [Hardware](https://github.com/gilhooleyd/PIOUS/wiki/Setup#pi-hardware-setup)
 * Set up your [SD Card](https://github.com/gilhooleyd/PIOUS/wiki/Setup#pi-sd-card-setup)
 * Install the [Arm Embedded Compiler](https://github.com/gilhooleyd/PIOUS/wiki/Setup#arm-embedded-compiler)

To run on the QEMU emulator, you need to:
 * Install [Vagrant](https://github.com/gilhooleyd/PIOUS/wiki/Setup#vagrant)
 * Set up [QEMU](https://github.com/gilhooleyd/PIOUS/wiki/Setup#qemu)

<br>
## Pi Hardware Setup

Before you begin, you will need the following hardware components:
 * [Raspberry Pi 2 Model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
 * [4-32 GB micro SD Card and Adapter](https://www.amazon.com/Sandisk-MicroSDHC-Memory-Card-Adapter/dp/B000WH6H1M)
 * Micro USB charging cable
 * HDMI compatible monitor
 * HDMI cable

The Raspberry Pi should be powered from an outlet, as your computer may not output enough voltage for it to function properly. If this is the case, you should see either a Rainbow square, or a lightning bolt icon appear in the top right corner of your monitor when you start the Raspberry Pi.

<br>
## Pi SD Card Setup

The OS will be loaded and run from the SD Card. To setup the SD Card, you need to:
 * [Format the SD Card](https://www.raspberrypi.org/documentation/installation/sdxc_formatting.md), and create a FAT32 `boot` partition (If you use the link, do not proceed with NOOBS instructions)
 * Download the [Raspbian OS Image](https://downloads.raspberrypi.org/raspbian_lite_latest)
 * [Write the image](https://www.raspberrypi.org/documentation/installation/installing-images/) to the SD Card
 * Copy over the following lines to your `config.txt`
```
kernel_old=1
disable_commandline_tags=1
disable_overscan=1
framebuffer_swap=0
disable_l2cache=0
```
 * After you build the OS, copy over the `kernel7.img` file to update it

<br>
## [Arm Embedded Compiler](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)

### Mac Installation:

* Download the Mac 64bit version of the ARM toolchain from the above link
* Create a directory for the toolchain: `mkdir /usr/local/gcc_arm`
* Move tarball into the directory: `mv ~/Downloads/gcc-arm-none-eabi-5_4-2016q3-20160926-mac,-d-,tar.bz2 /usr/local/gcc_arm/`
* Untar the toolchain: `cd /usr/local/gcc_arm && tar -xzf gcc-arm-none-eabi-5_4-2016q3-20160926-mac,-d-,tar.bz2`
* Delete the tarball: `rm gcc-arm-none-eabi-5_4-2016q3-20160926-mac,-d-,tar.bz2`
* Add the following line to your bashrc: `export PATH=$PATH:/usr/local/gcc_arm/gcc-arm-none-eabi-5_4-2016q3/bin/`
* Refresh bash config: `source ~/.bashrc`
* Verify that the following command successfully executes: `arm-none-eabi-gcc --version`

### Ubuntu / Debian Installation:

* Run: `sudo apt-get install arm-none-eabi-gcc`

### Fedora Installation:

* Run: `sudo yum install arm-none-eabi-gcc`

<br>
## [Vagrant](https://www.vagrantup.com/downloads.html)

Download the appropriate package and follow the instructions to install it on your machine.

<br>
## QEMU

### Getting Started

To get started download the repository to your choice. You will need to install [Vagrant](https://www.vagrantup.com/downloads.html) which is a lightweight wrapper for virtual box.
Once vagrant is installed, migrate to the directory where you have downloaded the code. 
Run the following command to create an Ubuntu image with the compiling toolchain built in:

`vagrant up`

Once the command finishes you can run `vagrant ssh` to connect to the Ubuntu image.
Your code is stored at `/vagrant/` and it is a copy of the code on your local machine. 
Edit the code on your local machine with your favorite text editor and it will be updated automatically!

When you are done working on the project, remember to run `vagrant halt` in the code directory to close your vagrant image.
Otherwise the Ubuntu image will constantly be running on the background of your computer. 

<br>
# Compiling and Running the OS

### Compiling:

* Verify that you have performed all steps for your target in the 'What do I have to do' section above
* `cd` into the root directory for the project (`Makefile` should be in the current directory)
* Run `make`
* Verify that `kernel7.img` and `kernel.elf` have been built

### Other Makefile Options:

The Makefile supports the following commands:
 * `make all`: Same as `make`, builds `pi`, `qemu` targets
 * `make pi`: Builds for Raspberry Pi 2 target. Generates `kernel7.img`
 * `make qemu`: Builds for QEMU Emulator target. Generates `kernel.elf`
 * `make depend`: Builds dependency files
 * `make clean`: Removes all build files

### Running on a Pi:

Insert the SD Card into your SD Card Adapter, then insert the Adapter into your computer.

Replace the `kernel7.img` on the SD Card with your newly built `kernel7.img`

Eject the SD Card Adapter, then insert the SD Card into the Raspberry Pi

Connect the Pi to the monitor with the HDMI cable, and plug in the micro-USB charger. The Pi should turn on (a green LED should flash), and the monitor should display the Raspberry Pi logo, followed by a rainbow screen, followed by the output of your kernel image.

After you've made a change to the kernel, unplug the power cable, eject the SD Card and copy over the new `kernel7.img`. You can then re-insert the SD card into the Pi, and plug in the power cable to see your new changes.

### Running with QEMU:

First, start up your virtual image with `vagrant up`, then log into it with `vagrant ssh`.

The command `make qemu` will generate the QEMU kernel image.
The command `run-qemu kernel.elf` will run the kernel image and display output.

Press `Control-A, X` to exit QEMU.

#### Running with QEMU GDB 

The command `run-qemu-gdb` will start the kernel image with a GDB server. To connect to this server, open another terminal window, and `vagrant ssh` into the virtual image, then run the following commands:
```
gdb
file /vagrant/kernel.elf
target remote localhost:1234

breakpoint c_entry
continue
```