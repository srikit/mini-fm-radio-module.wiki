### Building the firmware

Following software and hardware components are necessary to compile the FM stereo receiver module firmware:

* ST-LINK/V2 USB debugger / programmer.
* 2.54mm 4 pin pogo probe cable / adapter.
* [SDCC (Small Device C Compiler)](http://sdcc.sourceforge.net/) 3.8 or newer version.
* [stm8flash](https://github.com/vdudouyt/stm8flash) utility.

This firmware is developed in a Linux environment, and therefore it is recommended to use a Linux-based system to build the firmware. 

After the installation of the above software components, issue the following commands to compile the firmware:

      cd firmware
      make

After the successful compilation, the `fm-micro.ihx` file may need to generate in the firmware directory.

The compiled firmware files are also available to download at the [release](https://github.com/srikit/mini-fm-radio-module/releases) section of this project repository.

### Flash firmware

To flash the firmware attach ST-LINK/V2 USB programmer to the _J201_ using a 4-pin pogo probe cable. 

![Firmware upload ports](images/bottom-pcb-firmware.jpg)

If the STM8S003 chip is not flash with this firmware before, issue the following commands to update the option bytes of the MCU:

      make fuse
      make flash-fuse

To flash the firmware, issue the following command:

      make flash

If the firmware update fails, cut-and-open the _JP201_ jumper and flash the MCU. After the firmware update, close the _JP201_ jumper again.