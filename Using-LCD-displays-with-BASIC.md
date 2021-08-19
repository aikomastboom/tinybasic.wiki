## Connecting an LCD module

LCD modules come in various shapes. The 16 character, 2 lines shield is found frequently (https://create.arduino.cc/projecthub/electropeak/using-1602-lcd-keypad-shield-w-arduino-w-examples-e02d95). Better suited for the use with BASIC are the 20x4 modules described here https://www.instructables.com/Interfacing-20x4-LCD-with-Arduino/ 

I used the second module to build a AIM 65 clone computer (http://www.obsoletecomputermuseum.org/aim65/) and developed most of the code for it. The smaller module was also tested but it makes less sense as an output device for BASIC. There is no code for SPI lcd modules as I only have one with direct access. 

To active the LCD code, the ARDUINOLCD has to be set in the initial section of the code and the connecting pins have to be defined. This uses 700 bytes of PROGMEM and 37 bytes of RAM for the LCD code itself plus row*columns bytes for the terminal buffer. 

For the small shield standard definitions are included in the BASIC code. Set the LCDSHIELD macro in addition to the ARDUINOLCD macro. The buttons of the standard LCD shields are accessed reading analog input 14. This corresponds to A0 in the Arduino IDE. 

## Using an LCD as output device

After upload and start of the program the Arduino communicates on the serial device. set 2, 1 activates LCD output, set 2, 0 switches back to serial. If the flag STANDALONE is set, output goes directly to the LCD. This only makes sense with a PS2 keyboard (https://github.com/slviajero/tinybasic/wiki/PS2-Keyboard-Access). 

The LCD driver code in the BASIC code emulates a simple terminal. It handles scrolling down and cursor control. The following control characters are implemented

* Control B = 2: sets the cursor in the top left corner of the LCD.
* Control H = 8: sets the cursor back one character (but no delete).
* Control I = 9: sets the cursor forward one character.
* Control J = 10: line feed and carriage return. This is the standard new line character in the code. 
* Control K = 11: line feed, no carriage return.
* Control L = 12: form feed - clears the entire display, the buffer and positions the cursor top-left.
* Control M = 13: positions the cursor at the beginning of the actual line. 
* Control N = 14: turns on the cursor symbol.
* Control O = 15: turns off the cursor symbol.
* Delete = 127: deletes one character and sets the cursor one position back.

This is the minimum of cursor control for a terminal. PRINT, INPUT and program editing work well with this minimal terminal. PUT can be used to send any on the commands and create clean display output. 

 

 


  