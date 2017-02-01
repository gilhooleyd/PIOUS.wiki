## Project Structure

Our project is modeled on the [Linux kernel project](https://github.com/torvalds/linux), and thus loosely shares its code structure.

At the top layer, we have the `Makefile`, which builds the project, along with `main.c` and the other non-architecture-specific source files. It also contains the subdirectories `arch`, `drivers`, and `include`. Building the project will add the output file(s) for each specified target (`kernel.elf` and/or `kernel7.img`), and add build subdirectories for each target (`build_pi` and `build_qemu`). Finally, the top layer also holds the non-kernel-related files, such as the `README`, `Vagrantfile`, and `commands.sh` file.

The `arch` directory holds subdirectories for each target architecture supported by the project (currently `arm` for the Raspberry Pi, and `x86` for QEMU). These subdirectories hold essential source files specific to that architecture; namely, `boot.s` and `linker` must be present, and any other assembly helper files must be placed here as well.

The `drivers` directory holds the device driver implementations, which controls how the kernel interfaces with a hardware device for a specific architecture. "Stub" files are also used here for devices which aren't supported by a particular architecture.

The `include` directory holds the header files for all of the kernel modules. The files in this directory provide a complete interface for our kernel.

Finally the `build_pi` and `build_qemu` directories hold the intermediate build files for each of the targets. Namely, you can find the `.o` files, and alternate formats of the kernel here.

## Non-source code files

### Makefile

### Vagrantfile

### commands.sh

### Output files

## Architecture specific files

### linker

### boot.s

## Kernel

## Drivers