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

## Microcontroller

The ATmega32u4 MCU is shipped with the CKDIV8 fuse programmed, causing it to operate at 2 MHz while utilizing a 16 MHz oscillator crystal. 
To achieve the intended 16MHz clock frequency, the low fuse setting must be modified.
This adjustment cannot be accomplished via the USB interface. Instead, it requires connecting the MCU's SPI interface to an AVR programming tool.

There is a variety of available AVR programming tools. Two simple, budget-friendly, and readily available options are:
* [Arduino as ISP](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP)
* [USBASP](https://www.fischl.de/usbasp/)

Equipped with a programming tool, users have two viable choices for connecting it to the MCU:
* Employing a [TQFP-44 Programmer Adapter](https://www.aliexpress.com/item/1005004199718921.html) to reprogram the MCU before soldering it to the RAVA's PCB
* Soldering the MCU to the RAVA's PCB and then using the exposed ISP headers to reprogram the MCU

The easiest option is to use an USBASP connected to the RAVA's ISP headers as hwon in the figure below. We'll assume this scenario and proceed with the fuse programming using [AVRDUDE](https://github.com/avrdudes/avrdude/), an open software for downloading and uploading the on-chip memories of Microchip’s AVR MCUs. 

The AVRDUDE command used to reconfigure the fuses is
`avrdude -v -c usbasp -p m32u4 -U lfuse:w:0x:m`

For more information in the AVRDUDE parameters please see the [user manual](https://www.nongnu.org/avrdude/user-manual/avrdude_3.html).
For more information in the ATmega32u4 fuse parameters, please see the the [MCU datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf) and/or a [fuse calculator](http://eleccelerator.com/fusecalc/fusecalc.php?chip=atmega32u4).

### Bootloader
Sparkfun tutorial on installing a bootloader
https://learn.sparkfun.com/tutorials/installing-an-arduino-bootloader

https://github.com/sparkfun/Arduino_Boards/tree/main/sparkfun/avr/bootloaders/caterina

USB DFU Bootloader
https://www.microchip.com/en-us/product/atmega32u4#document-table

USB DFU Bootloader Datasheet
https://ww1.microchip.com/downloads/en/DeviceDoc/doc7618.pdf

## Testing

The test that can be performed at this stage is to check if the MCU is working and if the user's operational system can detect the device.
The randomness parameters can only be tested after uploading the firmware.
Without the firmware, the circuit does not generate the PWM signal used by the boost converter to produce the high voltage that stimulates the reverse Zener diodes into the avalanche noise.

After soldering all components to the PCB, the user should check for a potential short-circuit before powering the circuit.
This can be done with a multimeter tool configured to emit a noise in case of short-circuit
GND and 5V headers

The next step is to connect the circuit to a computer's USB port, check if the operational system detects it and configure to.

In Linux, type 
`sudo dmesg`



In Windows
driver

In Machintosh


