## Step-by-step procedure
1. Produce the RAVA's printed circuit board (PCB) 

asadasddsa

2. Gather the required components
2. Acquire all the circuit components
3. Solder the components to the PCB (the MCU requires special atention)

## Printed circuit board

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

USB DFU Bootloader Datasheet
https://ww1.microchip.com/downloads/en/DeviceDoc/doc7618.pdf
