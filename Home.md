1976 was the year of BASIC interpreters. The legendary Dr. Dobb's magazine published many articles on designs and implementations of Tinybasic interpreters. I have added a [zipped copy](https://github.com/slviajero/tinybasic/blob/main/dr_dobbs_journal_vol_01.zip) of the entire 1976 Dr. Dobb's to my archive. The articles are really fun reading. 

In the rainy summer weekends 2021 I first implemented a Tinybasic following essentially the specifications of the Dr. Wang Palo Alto BASIC using the [December article published by Roger Rauskolb.](https://github.com/slviajero/tinybasic/wiki/Unforgotten---Dr.-Wang's-BASIC) 

Writing this was easy at first but adding the Arduino features like lean serial code, PROGMEM and EEPROM use as well as array code was mildly challenging for various reasons. The original code offered 850 bytes useable for basic programs on a 1 kRAM 8080. It fitted into a 4k EPROM. The code with almost exactly the same features I write needs 11 kB on an Arduino Diecimila. User programs can be 640 bytes long on this 1 kB machine. As an Arduino is a Havard machine with a strictly separated program and data storage, a few things are harder to implement than on an 8080 where you can address the EPROM as normal storage.

The second source I used is Steve Wozniak's [preliminary manual on Apple 1 basic](https://github.com/slviajero/tinybasic/wiki/The-original-Apple-1-BASIC-manual). This language seems simple but is really hard to implement in a low memory design. Array and string code are hard to implement and to include in the existing Tinybasic framework. Implementing 2 digit variable names was easy, but array code added the complexity of left hand side evaluation of expressions. This is implemented already but the variables are not differentiated. There is currently only one array @() like in Palo Alto BASIC but added memory management code is not too difficult once the parse is written. I am working on strings right now.

More articles in this Wiki
- https://github.com/slviajero/tinybasic/wiki/All-the-things-you-need-to-know-in-a-nutshell (language features explained briefly)
- https://github.com/slviajero/tinybasic/wiki/Hardware-Platforms (hardware platform I am testing against and hardware features)
- https://github.com/slviajero/tinybasic/wiki/Interpreter-architecture-and-how-to-add-own-commands-and-function (the interpreter architecture and how to add own code)
- https://github.com/slviajero/tinybasic/wiki/Memory-consumption-and-interpreter-variables (a few words on memory)



