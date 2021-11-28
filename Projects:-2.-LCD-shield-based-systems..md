# Using BASIC on a UNO with the LCD shield

## What do need?

* an Arduino UNO or MEGA
* a standard LCD shield with buttons
* a USB Cable to connect it to your computer
* the working Arduino IDE on your computer

![The UNO and the shield](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4211.png?raw=true)

## What to do?

Load the interpreter like in https://github.com/slviajero/tinybasic/wiki/Projects:-1.-Getting-started-on-Arduino 

Compile with the settings in "Getting started" plus 

`#define LCDSHIELD`

`#define DISPLAYCANSCROLL`


![Stopwatch](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4223.png?raw=true)