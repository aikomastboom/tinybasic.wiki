# Using BASIC on a UNO with the LCD shield

## What do need?

* an Arduino UNO or MEGA
* a standard LCD shield with buttons
* a USB Cable to connect it to your computer
* the working Arduino IDE on your computer
* the Arduino LiquidCrystal library https://www.arduino.cc/en/Reference/LiquidCrystal

![The UNO and the shield](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4211.png?raw=true)

## What to do?

Load the interpreter like in https://github.com/slviajero/tinybasic/wiki/Projects:-1.-Getting-started-on-Arduino and compile with the same settings plus 

`#define LCDSHIELD`

`#define DISPLAYCANSCROLL`

This activates the display driver and the hardware code for the LCD shield. 

## Example code - the stopwatch

![Stopwatch](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4223.png?raw=true)