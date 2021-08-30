## Mac, Linux and all the rest that can fork() and exec()

The program comes in one source file, 4500 lines in total, there is no header file or anything else. Just compile basic.c with gcc and you get a running executable. Make sure that the ARDUINO extension in the beginning are unset and adjust the memory size to the desired value. Everything up to 0x7FFF works. Larger memory sizes are possible but then commands like SIZE, FRE(0) etc. produce weird outputs. 

## Windows 

basic.c can be compiled with MINGW gcc just like on Mac/Linux. (https://sourceforge.net/projects/mingw/). Define the MINGW macro in the code (see next section).

## Arduino, ESP and the likes

You use the file Tinybasic/Tinybasic.ino and import it to the Arduino IDE. The file is strictly identical to basic.c. There may be some differences only in the initial lines with the Arduino definitions. 

This is the first section which currently looks like this in basic.c. Comments are removed here.

`#undef ESP8266`

`#undef MINGW`

`#undef ARDUINOLCD`

`#undef LCDSHIELD`

`#undef ARDUINOEEPROM`

`#define HASFORNEXT`

`#define HASGOSUB`

`#define HASDUMP`

`#undef USESPICOSERIAL`

`#define MEMSIZE 4096`

`#undef ARDUINOPS2`

`#undef ARDUINOI2C`

`#undef ARDUINOTFT`

`#undef ARDUINOSD`

`#undef STANDALONE`

You can set the features by defining the appropriate macros. 

### ESP8266 

#define ESP8266 has to be set if you compile for ESP8266 in the Arduino IDE. It tiggers the correct loading of some headers around PROGMEM. There is no change in functionality. 

### ARDUINOLCD, LCDSHIELD, and ARDUINOI2C

Includes the LCD library. You will need to define the size and pins for your lcd in the code. If you have a standard shield connected, you can define the macro LCDSHIELD and the pin values are set for you. Defining ARDUINOI2C activates the I2C code. Only the size of the display has to be set in the code. 

### ARDUINOEEPROM 

Activates the EEPROM code. Saving and loading files from EEPROM is possible and an EEPROM array can be used to store data permanently. 



