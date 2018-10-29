#SAA1099

 * Prototype 1: Teensy++ 2.0 with a 8MHz clock generated using Timer0. Raw AVR programming.
 * Prototype 2: Teensy++ 2.0 with a 8MHz clock generated using Timer0. Teensyduino.
   * Issue 1: Timer0 is used by delay functions.
   * Issue 2: DTACK is not wired, hence fixed delay times in register writing.
 * Firmware/Software: a simple serial port script player.
