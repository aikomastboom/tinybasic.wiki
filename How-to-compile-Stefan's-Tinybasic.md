## Mac, Linux and all the rest that can fork() and exec()

The program comes in one source file with approx. 7000 lines in total, there is no header file or anything else. Just compile basic.c with gcc and you get a running executable. Make sure that the ARDUINO extension in the beginning are unset and adjust the memory size to the desired value and define the language features.

## Windows 

basic.c can be compiled with MINGW gcc just like on Mac/Linux. (https://sourceforge.net/projects/mingw/). Define the MINGW macro in the code (see next section). 

## MSDOS

Slightly exotic port. Use the dosify script on a Mac on basic.c to generate a dos basic.c source code. This script add CR and removes oneline comment. This file can be compiled with Turbo C version 2.01. It cannot be loaded in the editor because it is too big. The command line compiler tcc works well. 

## Arduino, ESP and the likes

You use the file Tinybasic/Tinybasic.ino and import it to the Arduino IDE. The file is strictly identical to basic.c. There may be some differences only in the initial lines with the Arduino definitions. 

You can set the features by defining the appropriate macros at the beginning of the code. 

### ESP8266, RP2040, ARDUINODUE 

#define ESP8266 has to be set if you compile for ESP8266 in the Arduino IDE. It tiggers the correct loading of some headers around PROGMEM. There is no change in functionality. Same for RP2040 and DUE boards. Main difference here is the absence of PROGMEM, EEPROM and some Arduino library functions in some of the boards.

### LCDSHIELD, ARDUINOI2CLCD and ARDUINOTFT

Displays can be connected and used as output devices with basic terminal functions. 16*2, 20*4 LCD displays are supported by default. They use the lcd and i2c libraries. TFT screens can be added using the UTFT library. All displays are driven by one generic display driver.

### ARDUINOEEPROM 

Activates the EEPROM code. Saving and loading files from EEPROM is possible and an EEPROM array can be used to store data permanently. 

### SD card filesystems ARDUINOSD

SD cards shields can be connected using the sd fat libraries.

### Serial printers ARDUINOPRT

Activates the serial printer features on Serial1. 
