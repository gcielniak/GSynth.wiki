## Chip Connections

### Pokey

Pokey requires the following connections:
* input: x4 address (A0-A3), x8 data (D0-D7), x1 clock (CLK), x1 chip select (CSx), x1 read/write (RW);
* output: x1 mono signal (AUD_x).

![pokey](https://github.com/gcielniak/GSynth/raw/master/images/pokey_conn.png)

The clock signal should be normally set to 1.7897725 MHz for NTSC or 1.7734470 MHz for PAL. In the proposed synthesiser the frequency is set to 2 MHz as it is easier to generate the clock signal from the microcontroller's 16 MHz clock. Other (lower) clock frequencies are possible but might affect the reading/writing routines.

The address bus selects one of the 16 data registers. In Pokey, different registers are accessible and read and write times (refer to the following table). Since the audio registers cannot be read directly, their copy should be stored in the microcontroller's RAM.

<table>
<caption>POKEY registers</caption>
<th>Address</th><th colspan="2">Write</th><th colspan="2">Read</th>
<tr><td></td><td>Name</td><td>Description</td><td>Name</td><td>Description</td></tr>
<tr><td>0</td><td>AUDF1</td><td>audio channel 1 frequency</td><td>POT0</td><td>value of potentiometer 0</td><tr><td>1</td><td>AUDC1</td><td>audio channel 1 control</td><td>POT1</td><td>value of potentiometer 1</td><tr><td>2</td><td>AUDF2</td><td>audio channel 2 frequency</td><td>POT2</td><td>value of potentiometer 2</td><tr><td>3</td><td>AUDC2</td><td>audio channel 2 control</td><td>POT3</td><td>value of potentiometer 3</td><tr><td>4</td><td>AUDF3</td><td>audio channel 3 frequency</td><td>POT4</td><td>value of potentiometer 4</td><tr><td>5</td><td>AUDC3</td><td>audio channel 3 control</td><td>POT5</td><td>value of potentiometer 5</td><tr><td>6</td><td>AUDF4</td><td>audio channel 4 frequency</td><td>POT6</td><td>value of potentiometer 6</td><tr><td>7</td><td>AUDC5</td><td>audio channel 4 control</td><td>POT7</td><td>value of potentiometer 7</td><tr><td>8</td><td>AUDCTL</td><td>audio control</td><td>ALLPOT</td><td>state of potentiometer lines</td></tr>
<tr><td>9</td><td>STIMER</td><td>start timers</td><td>KBCODE</td><td>keyboard code</td></tr>
<tr><td>A</td><td>SKRES</td><td>serial port status (SKSTAT) reset</td><td>RANDOM</td><td>random number</td></tr>
<tr><td>B</td><td>POTGO</td><td>start scanning potentiometers</td><td></td><td></td></tr>
<tr><td>C</td><td></td><td></td><td></td><td></td></tr>
<tr><td>D</td><td>SEROUT</td><td>serial port output</td><td>SERIN</td><td>serial port input</td></tr>
<tr><td>E</td><td>IRQEN</td><td>enable interrupt</td><td>IRQST</td><td>interrupt status</td></tr>
<tr><td>F</td><td>SKCTLS</td><td>serial port control</td><td>SKSTAT</td><td>serial port status</td></tr>
</table>

Writing to registers involves the following steps:
- set write enable (RW=0), set addresses and data values, select chip (CSx=0), wait for the address and data to be written, deselect the chip (CSx=1). Addresses are written on the raising edge of CLK signal and data on the next falling edge. The worst case scenario is 2 CLK cycles which corresponds to 1 us @ CLK=2MHz.

Reading from registers involves the following steps:
- set read enable (RW=1), set address, select chip (CSx=0), wait for the address to be written, read data, deselect the chip (CSx=1). Addresses are written on the raising edge of CLK signal and data is available on the next falling edge. The worst case scenario is 2 CLK cycles which corresponds to 1 us @ CLK=2MHz.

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