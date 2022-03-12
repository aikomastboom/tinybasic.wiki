# IoT BASIC in a Nutshell

1976 was the year of BASIC interpreters. The legendary Dr. Dobb's magazine published many articles on designs and implementations of Tinybasic interpreters [[Dobbs1976]](https://github.com/slviajero/tinybasic/blob/main/docs/dr_dobbs_journal_vol_01.zip). The articles are really fun reading. 

In the rainy summer weekends of 2021 I decided to write a BASIC interpreter from scratch. Palo Alto and Apple 1 BASIC were the starting points. After that the project has grown quite a bit. It is now an (almost) Dartmouth standard type BASIC with (optional) floating points numbers, strings, arrays and IoT capabilities for various micro controllers. It has display drivers, hardware access and a few other unusual features for BASIC.

The core BASIC language was based the specifications of the Dr. Wang Palo Alto BASIC using the December article published by Roger Rauskolb [[Palo Alto BASIC]](https://github.com/slviajero/tinybasic/wiki/Unforgotten:-Palo-Alto-BASIC). No code from any source was used, just the language specification.

The second source I used is Steve Wozniak's [preliminary manual on Apple 1 basic](https://github.com/slviajero/tinybasic/wiki/The-original-Apple-1-BASIC-manual). The interpreter is compatible to the 1976 Apple Integer BASIC. See [[here for differences and language features]](https://github.com/slviajero/tinybasic/wiki/Language-features-of-Stefan's-BASIC-as-compared-to-Dr.-Wang's-Palo-Alto-BASIC,-Apple-1-BASIC,-and-Dartmouth-BASIC). It uses the string logic of Apple Integer BASIC which is not compatible with MS or Dartmouth BASIC.

It is worth mentioning the legendary book 101 BASIC Computer Games as well. A copy of the 1975 edition can be found [[here]](ftp://bitsavers.informatik.uni-stuttgart.de/pdf/dec/_Books/101_BASIC_Computer_Games_Mar75.pdf). It is said that this was one main source of inspiration for Apple Integer BASIC. All the BASIC programs from this book have been typed in. I forked the repo here https://github.com/slviajero/bcg. They don't run because they have been ported to another BASIC dialect but maybe I will rewrite some of them.

Introduction articles in this Wiki
- [Language features explained briefly](https://github.com/slviajero/tinybasic/wiki/All-the-things-you-need-to-know-in-a-nutshell) 
- [Hardware platforms for BASIC](https://github.com/slviajero/tinybasic/wiki/Hardware-Platforms) 
- [How to compile and interpreter architecture ](https://github.com/slviajero/tinybasic/wiki/How-to-compile-Stefan's-BASIC-(and-how-it-works))

The implementation here grew beyond the Apple Integer BASIC language set and now offers floating point, printing, terminal support, Arduino I/O and file I/O as optional language set. Networking and some IoT features are also added. Storing in and running programs from EEPROM is possible on the AVR platforms. Building standalone computers is possible. [See the project page for more info on what one can do with this piece of software.](https://github.com/slviajero/tinybasic/wiki/Projects:-1.-Getting-started-on-Arduino)

The interpreter runs on Arduino AVR 8bit and 32 bit platform. FreeRTOS based systems like ESP8266 and ESP32 are supported as well as the SAMD and MbedOS microcontrollers. Raspbian is also supported including some basic I/O through the wiringPI library.

An Arduino based standalone computer using this BASIC interpreter:

![DUE based standalone system](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4228.png?raw=true)

