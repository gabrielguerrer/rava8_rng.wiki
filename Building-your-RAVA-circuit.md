## PCB and components

The first step is to produce to the RAVA's printed circuit board (PCB). 
Several companies offer the PCB crafting service, using as input the gerber file made avaliable in the github repository.
The user then chooses if he/shw will buy all the required components

The next step is to acquire all the circuit components

The user may opt by asking the PCB company to solder the components
usinmg the BOM and CPL files made available

If the user is mannualy soldering the components
correct polatiries of the 6 Zener diodes
1 diode
correct side of the 4 IC components (MCU, CMP, OA1, OA2)

Attention with the MCU as described b

After soldering all components to the PCB, the user should check for a potential short-circuit before powering the circuit.
This can be done with a multimeter tool configured to emit a noise in case of short-circuit
GND and 5V headers


## Microcontroller

The ATmega32u4 MCU is shipped with the CKDIV8 fuse programmed, causing it to operate at 2 MHz while utilizing a 16 MHz oscillator crystal. 
To achieve the intended 16MHz clock frequency, the fuse setting must be modified.
This adjustment cannot be accomplished via the USB interface. 
Instead, it requires connecting the MCU's SPI interface to an AVR programming tool.

There is a variety of available AVR programming tools. Two simple, budget-friendly, and readily available options are
* [Arduino as ISP](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP)
* [USBASP](https://www.fischl.de/usbasp/)

Equipped with a programming tool, users have two viable choices for connecting it to the MCU
* Employing a TQFP-44 Programmer Adapter to reprogram the MCU before soldering it to the RAVA's PCB
* Soldering the MCU to the RAVA's PCB and then using the exposed ISP headers to reprogram the MCU

The photo below shows both options connected to an USBASP programmer. 

![MCU SPI to USBASP](https://github.com/gabrielguerrer/rng_rava/blob/main/images/wiki_mcu_spi_usbasp.jpg)

### Fuses

To configure the fuses of Microchip's AVR MCUs, we rely on [AVRDUDE](https://github.com/avrdudes/avrdude/), an open-source software designed to manipulate on-chip memories. 

The command used to reprogram the lfuse, hfuse, efuse, and lock bytes is

`avrdude -v -c usbasp -p m32u4 -e -U lfuse:w:0xff:m -U hfuse:w:0xd9:m -U efuse:w:0xf3:m -U lock:w:0xcf:m`

If using Arduino as ISP as the programming tool, adapt the avrdude command by replacing `-c usbasp` with `-c avrisp` and including `-P /dev/ttyACM0 -b 19200`. The -P flag designates the port to which the Arduino is connected. If in a Windows system, adjust this to the appropriate COM port.

The employed fuse values correspond to configuration choices which can be visualized through the use of [this fuse calculator](http://eleccelerator.com/fusecalc/fusecalc.php?chip=atmega32u4)

![Fuse options](https://github.com/gabrielguerrer/rng_rava/blob/main/images/wiki_mcu_fuses.jpg)

In summary, the specified fuse values states that
* The MCU will operate within a clock derived from a Low Power Crystal Oscillator of 8MHz or 16MHz (CKSEL and CKDIV8)
* It is not possible to modify the bootloader via the USB interface (LOCKBIT 4&5)
* It is possible to upload firmware via the USB interface (SPIEN)
* Upon an external reset signal, the device will initiate the bootloader (HWBE)

For more information in the AVRDUDE parameters, see the [user manual](https://www.nongnu.org/avrdude/user-manual/avrdude_3.html).

For more information in the ATmega32u4 fuse parameters, see the the [ATmega32u4 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf).

### Bootloader

The bootloader is the program that enables firmware updates through the device's USB interface.

Since the MCU is shipped from the factory with LB1 and LB2 lock bits enabled, the fuses are effectively locked, rendering them unmodifiable except through the `-e` (erase memory) command. 
Consequently, the previous command used to reconfigure the fuses resulted in the erasure of the bootloader.

To restore the default bootloader, download it from the [manufacturer's website](https://www.microchip.com/en-us/product/atmega32u4#document-table). For more information about the DFU bootloader, refer to its [datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/doc7618.pdf).
Then, upload it with the following command

`avrdude -v -c usbasp -p m32u4 -U flash:w:/path_to_the/ATMega32U4-usbdevice_dfu-1_0_0.hex`


## MCU interface with the OS

The test that can be performed at this stage is to check if the user's operational system can detect the MCU.

The next step is to connect the circuit to a computer's USB port, check if the operational system detects it and configure to.

In Linux, type 
`sudo dmesg`

In Windows
driver

In Machintosh

## Next steps

The randomness characteristics of the device can only be tested after uploading the firmware.
Without the firmware, the circuit does not generate the PWM signal used by the boost converter to produce the high voltage that stimulates the reverse Zener diodes into the avalanche noise.

To upload the RAVA's firmware please see the Documentation section of the project [rng_rava_firmware](https://github.com/gabrielguerrer/rng_rava_firmware/).

After having uploaded the proper firmware, move to the next section ["Testing your RAVA circuit"]().


