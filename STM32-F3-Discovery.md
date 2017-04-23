# STM32 F3 Discovery Target Configuration

## ST-Link

There is an openocd-based configuration already defined in the Makefile. Users of the V2.1 will need to change the line that says

```bash
source [find interface/stlink-v2.cfg]
```

to say

```bash
source [find interface/stlink-v2-1.cfg]
```

## Black Magic Probe conversion

It is possible to reflash the ST-Link debug probe on-board the Discovery PCB, to the Black Magic Probe firmware. For those unfamiliar, the [Black Magic Probe](https://github.com/blacksphere/blackmagic/wiki) or BMP is an awesome piece of JTAG/SWD debug hardware that is fully open-source from the ground up and is capable of debugging almost any Cortex-A and Cortex-M ARM target. It provides a standard CDC-ACM Virtual Serial Port-based debug and UART-USB interface to any hardware, allowing completely cross-platform operation. It is exceptionally well-documented, and I would personally recommend you support the devs by purchasing a BMP hardware unit via your local reseller (resellers are noted on their Github page linked here).

For those of us who don't have time or are too poor, it is beneficial to just flash the BMP firmware onto the existing ST-Link V2/V2.1 debugger on the F3 Discovery board. This also allows an almost jumper-free debug experience, as all connections are already present on the Discovery board. For the purpose of this procedure, access to a Linux box is assumed. Those not using Linux can try adapting these instructions to their OS of choice, or install a virtual machine.

First, head over to the BMP Github and clone their firmware source:

```bash
git clone https://github.com/blacksphere/blackmagic.git
```

If you don't already have the "arm-none-eabi" toolchain, you will need to acquire that. On most Debian-like distros, this can be done with:

```bash
sudo apt-get install gcc-arm-none-eabi
```

Alternatively (and preferably) it would be best to just add one of the toolchains included in this Git repo in your system's PATH variable, at least for the current session.

Next...

```bash
cd blackmagic
make
cd src
make clean
make PROBE_HOST=stlink
```

(instructions borrowed out of https://wiki.paparazziuav.org/wiki/STLink)

Now, you should have a "blackmagic.bin" and "blackmagic_dfu.bin" sitting in the current directory.

You also need [Texane's](https://github.com/texane) stlink tools. This will include the "st-util" program that lets us burn binaries into the flash memory and manage lock bits on various STM32 devices.

Go ahead and fetch the repo:

```bash
git clone https://github.com/texane/stlink
```

Next, follow the tutorial on the [Github page](https://github.com/texane/stlink/blob/master/doc/compiling.md).

An alternative to the above procedure of compiling from source is installation via your distro package manager. Please refer to Texane's tutorial on the stlink repo home page for more info on this.

## Next Steps

It is a good idea to look at the Black Magic Probe [quickstart](https://github.com/blacksphere/blackmagic/wiki/Getting-Started) regarding initial setup and use of the Virtual COM port and GDB server functionalities provided.