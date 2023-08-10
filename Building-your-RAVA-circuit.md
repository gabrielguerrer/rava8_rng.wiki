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
To achieve the intended 16MHz clock frequency, the low fuse setting must be modified.
This adjustment cannot be accomplished via the USB interface. Instead, it requires connecting the MCU's SPI interface to an AVR programming tool.

There is a variety of available AVR programming tools. Two simple, budget-friendly, and readily available options are
* [Arduino as ISP](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP)
* [USBASP](https://www.fischl.de/usbasp/)

Equipped with a programming tool, users have two viable choices for connecting it to the MCU
* Employing a TQFP-44 Programmer Adapter to reprogram the MCU before soldering it to the RAVA's PCB
* Soldering the MCU to the RAVA's PCB and then using the exposed ISP headers to reprogram the MCU

The photo below shows both options connected to the USBASP programmer. Both are equally viable, but we'll assume the use of USBASP connected to the RAVA's ISP for the following steps.

### Fuses

Next, we proceed with fuse programming using [AVRDUDE](https://github.com/avrdudes/avrdude/), an open software for downloading and uploading the on-chip memories of Microchip’s AVR MCUs. 
The AVRDUDE command used to reconfigure the fuses is

`avrdude -v -c usbasp -p m32u4 -e -U lfuse:w:0xff:m -U hfuse:w:0xd9:m -U efuse:w:0xf3:m -U lock:w:0xcf:m`

Those fuses values corresponds to the following choices (viewed using [this fuse calculator](http://eleccelerator.com/fusecalc/fusecalc.php?chip=atmega32u4))

![Fuse options](https://github.com/gabrielguerrer/rng_rava/tree/main/images/wiki_mcu_fuses.png)

Resuming, it states that: 
* The MCU will operate within a clock derived from a Low Power Crystal Oscillator of 8MHz or 16MHz (CKDIV8)
* It is possible to upload firmware via USB (SPIEN)
* The device loads the bootloader after a external reset pulse (HWBE)
* It is not possible to modify the bootloader via USB port (LOCKBIT 4&5)

For more information in the AVRDUDE parameters please see the [user manual](https://www.nongnu.org/avrdude/user-manual/avrdude_3.html).

For more information in the ATmega32u4 fuse parameters, please see the the [ATmega32u4 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf).

### Bootloader

As the MCU comes from factory with LB1 and LB2 lock bits programmed, the fuses are locked and can only be changed by issuing the -e erase memory command. Hence, the default bootloader was erased the previous command and needs to be uploaded again.
First, download it from the [MCU's manufacturer website](https://www.microchip.com/en-us/product/atmega32u4#document-table). 
More details of the DFU Bootloader can be seen in the following [datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/doc7618.pdf).
Next, the AVRDUDE command used to upload the bootloader is

`avrdude -v -c usbasp -p m32u4 -U flash:w:/path_to_the/ATMega32U4-usbdevice_dfu-1_0_0.hex`

If using the Arduino as ISP as the programming tool, change the avrdude commands by switching to `-c avrisp` and including `-P /dev/ttyACM0 -b 19200`, where -P informs the port to which the Arduino is connected (/dev/ttyACMi is a Linux option, if in Windows, change to the appropriate COMi).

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


