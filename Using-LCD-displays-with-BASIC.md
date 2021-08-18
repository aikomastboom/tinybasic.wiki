## Connecting an LCD module

LCD modules come in various shapes. The 16 character, 2 lines shield is found frequently (https://create.arduino.cc/projecthub/electropeak/using-1602-lcd-keypad-shield-w-arduino-w-examples-e02d95). Better suited for the use with BASIC are the 20x4 modules described here https://www.instructables.com/Interfacing-20x4-LCD-with-Arduino/ 

I used the second module to build a AIM 65 clone computer (http://www.obsoletecomputermuseum.org/aim65/) and developed most of the code for it. The smaller module was also tested but it makes less sense as an output device for BASIC. There is no code for SPI lcd modules as I only have one with direct access. 

To active the LCD code, the ARDUINOLCD has to be set in the initial section of the code and the connecting pins have to be defined. This uses 700 bytes of PROGMEM and 37 bytes of RAM for the LCD code itself plus row*columns bytes for the terminal buffer. 

## Using an LCD as output device

After upload and start of the program the Arduino communicates on the serial device. set 2, 1 activates LCD output, set 2, 0 switches back to serial. If the flag STANDALONE is set, output goes directly to the LCD. This only makes sense with a PS2 keyboard (https://github.com/slviajero/tinybasic/wiki/PS2-Keyboard-Access). 


 


  