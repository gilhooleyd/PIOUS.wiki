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