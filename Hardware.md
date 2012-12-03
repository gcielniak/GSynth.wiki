## Hardware

To program microcontrollers without the need of removing the part from the board, it is necessary to use a bootloader - a program that resides in a dedicated part of the microcontroller's memory which can be invoked at the start up. Ordinary ATMEL microcontrollers (without the USB support) require a separate procedure for uploading the bootloader (using some other programmer). The current version of the synth boards use USBaspLoader (based on the V-USB library) that can be programmed using the AvrDude software. ATMEL USB microcontrollers have a factory burnt-in default bootloader (USB DFU Bootloader) and can be programmed using the Flip software.

### USBaspLoader
* needs some changes to the sources (usb pins and init condition)
* USBasp driver

ATMega16: High Fuse: 0xC8, Low Fuse: 0xDF, Lock Fuse: 0x2F, address: 0x3800 

ATMega32: High Fuse: 0xCA, Low Fuse: 0xDF, Lock Fuse: 0x2F, address: 0x7800

### Firmware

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