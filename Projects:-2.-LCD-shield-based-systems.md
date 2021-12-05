# Using BASIC on a UNO with the LCD shield

## What do need?

* an Arduino UNO or MEGA
* a standard LCD 16*2 shield with buttons, mine is from [SainSmart](https://www.sainsmart.com/products/1602-lcd-module-v3-display-with-keypad) 
* a USB Cable to connect it to your computer
* the working Arduino IDE on your computer
* the Arduino LiquidCrystal library https://www.arduino.cc/en/Reference/LiquidCrystal

![The UNO and the shield](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4211.png?raw=true)

## What to do?

Load the interpreter like in [Project 1](https://github.com/slviajero/tinybasic/wiki/Projects:-1.-Getting-started-on-Arduino). Use the settings of this project for the language features but add

`define HASVT52`

Change the definitions in the hardware section to

`#define LCDSHIELD`

`#define DISPLAYCANSCROLL`

This activates the display driver and the hardware code for the LCD shield. Compile and upload the script.



## Example code - the stopwatch

![Stopwatch](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4223.png?raw=true)