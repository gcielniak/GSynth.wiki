## Chip Connections

### Pokey

Pokey requires the following connections:
* input: x4 address (A0-A3), x8 data (D0-D7), x1 clock (CLK), x1 chip select (CSx), x1 read/write (RW);
* output: x1 mono signal (AUD_x).

![pokey](https://github.com/gcielniak/GSynth/raw/master/images/pokey_conn.png)

The clock signal should be normally 1.7897725 MHz (NTSC), 1.7734470 MHz for PAL. In the proposed synthesiser the frequency is set to 2 MHz as it is easier to generate the clock signal from the microcontroller's 16 MHz clock. Other (lower) clock frequencies are possible but might affect the reading/writing routines.
 
## Microcontrollers 

To program microcontrollers without the need of removing them from the board, it is necessary to use a bootloader - a program that resides in a dedicated part of the microcontroller's memory which can be invoked at the start up.
### USB microcontrollers
ATMEL USB microcontrollers (including MEGA32U4 used in the synthesiser) have a factory burnt-in default bootloader (USB DFU Bootloader) and can be programmed by using the Flip software. Some of the prototypes are based on [Teensy++ 2.0](http://www.pjrc.com/teensy/) that come with their own programmer available at the manufacturer's site.

### V-USB
The older versions of the synthesiser come with ordinary ATMEL microcontrollers (without the USB support ,e.g. ATMEGA32). These devices require a special circuit that will enable USB communication and a separate bootloader for programming (i.e., [V-USB](http://www.obdev.at/products/vusb/index.html)). This bootloader is supported by the AvrDude software. 

The original V-USB library needs a couple of changes to be usable with own projects:
* needs some changes to the sources (usb pins and init condition);
* requires programming of fuses
 * ATMega16: High Fuse: 0xC8, Low Fuse: 0xDF, Lock Fuse: 0x2F, address: 0x3800;
 * ATMega32: High Fuse: 0xCA, Low Fuse: 0xDF, Lock Fuse: 0x2F, address: 0x7800

## Firmware

One important functionality of the proposed synth is MIDI communication over USB. For standard microcontrollers this is realised by help of the V-USB library. For USB microcontrollers this functionality is based on the LUFA library.

## Chip Limitations
* AY
 * common noise frequency
 * common envelope shape
 * common envelope frequency

## Algorithms
* NoteOn/Off
 * check the last note in the memory
 * release respective voices
 * decrease the poly count
 * push note into memory
 * check if the poly count reached maximum or if instrument is mono
 * if so find the oldest voices assigned to this channel and refresh their age
 * otherwise assign new set of voices
 * set note and volume
 * switch off all unused voices