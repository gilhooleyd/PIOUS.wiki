# Compilation Tools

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
# Compiling and Running the OS

### Compiling:

* Verify that all packages under the 'Compilation Tools' section above are installed on your machine
* `cd` into the root directory for the project (`Makefile` should be in the current directory)
* Run `make`
* Verify that `kernel7.img` has been built

### Other Makefile Options:

### Running on a Pi:

<br>
# QEMU

## Getting Started

To get started download the repository to your choice. You will need to install [Vagrant](https://www.vagrantup.com/downloads.html) which is a lightweight wrapper for virtual box.
One vagrant is installed, migrate to the directory where you have downloaded the code. 
Run the following command to create an Ubuntu image with the compiling toolchain built in:

`vagrant up`

Once the command finishes you can run `vagrant ssh` to connect to the Ubuntu image.
Your code is stored at `/vagrant/` and it is a copy of the code on your local machine. 
Edit the code on your local machine with your favorite text editor and it will be updated automatically!

When you are done working on the project, remember to run `vagrant halt` in the code directory to close your vagrant image.
Otherwise the Ubuntu image will constantly be running on the background of your computer. 

## Running the Code

In order to run the code navigate to `/vagrant` on the Ubuntu image and run `source commands.sh`.
The command `make q-all` will generate the QEMU kernel image.
The command `run qemu/kernel.bin` will run kernel image and display output.

The shortcut `Control-A, X` exits QEMU.

### Running the code with GDB 

The command `run-gdb` will start the kernel image with a GDB server. You can connect to this server by running the following commands
```
arm-none-eabi-gdb
file /vagrant/qemu/kernel.elf
target remote localhost:1234

breakpoint c_entry
continue
```