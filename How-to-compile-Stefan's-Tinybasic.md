## Mac, Linux and all the rest that can fork() and exec()

The program comes in one source file basic.c. Up to now there is no header file or anything else. Just compile basic.c with gcc and you get a running executable. Make sure that the ARDUINO extension in the beginning are unset and adjust the memory size to the desired value and define the language features.

## Windows 

basic.c can be compiled with MINGW gcc just like on Mac/Linux. (https://sourceforge.net/projects/mingw/). Define the MINGW macro in the code (see next section). 

## MSDOS

Slightly exotic port. Use the dosify script on a Mac on basic.c to generate a dos basic.c source code. This script add CR and removes oneline comment. This file can be compiled with Turbo C version 2.01. It cannot be loaded in the editor because it is too big. The command line compiler tcc works well. 

## Arduino, ESP and the likes

You use the file Tinybasic/Tinybasic.ino and import it to the Arduino IDE. The file is strictly identical to basic.c. There may be some differences only in the initial lines with the Arduino definitions. These definitions control language features and hardware support. In the future the hardware support part will be reworked and separated from the code. At this stage I prefer to keep it in one file.

## Language features

The language feature section of the code in version 1.2 look like this.

`#define HASAPPLE1`

`#define HASARDUINOIO`

`#define HASFILEIO`

`#define HASTONE`

`#define HASPULS`

`#define HASSTEFANSEXT`

`#define HASERRORMSG`

`#define HASVT52`

`#define  HASFLOAT`

`#undef  HASGRAPH`

`#define HASDARTMOUTH`

`#define HASDARKARTS`

`#define HASIOT'

The core language set is Palo Alto Tinybasic (although I never used any code from this BASIC, only the language defintion was used). All other features of the language have to be activated by the macros in this part of the code.

* HASAPPLE1: strings, arrays, all commands related with it, logical expressions, peek and poke
* HASARDUINOIO: writing und reading from analog and digital pins, millisecond time and delay function
* HASFILEIO: commands to open and close files, reading and writing to files. This only makes sense if the target system has a filesystem. Otherwise the commands are all no operation but exist.
* HASTONE: the Arduino tone function
* HASPULESE: the Arduino pulse function
* HASSTEFANSEXT: extensions I added to the language set and that I found important, some functions like SQR and POW (exponentation), GET and PUT for single character output, memory dump, and extension to FOR NEXT, CALL and USR
* HASERRORMSG: error messages 
* HASV52: VT52 escape sequence handling for displays, only makes sense if the system has a display connected
* HASFLOAT: floating point support including the functions SIN, COS, TAN, ATAN, LOG, and EXP, please read more about number types further down
* HASGRAPH: graphics functions for TFT or VGA displays
* HASDARTMOUTH: ON GOTO/GOSUB, DEF FN, DATA/READ/RESTORE commands present in the early BASIC standards
* HASDARKARTS: low level interpreter functions accessible to the user with many side effects, MALLOC and FIND to allocate memory on the heap, EVAL to convert strings to command lines at runtime and execute them
* HASIOT: under development, commands around iterables and streams, currently only AVAIL is implemented to find out if there is input, more to come soon.

The language features are fairly independent and can be activated in any combinations. There may be combinations which are more useful than others. 

## Hardware definitions

The hardware definition section in the code in version 1.2 looks like this 

`#undef USESPICOSERIAL `

`#undef ARDUINOPS2`

`#undef ARDUINOPRT`

`#define DISPLAYCANSCROLL`

`#undef ARDUINOLCDI2C`

`#undef LCDSHIELD`

`#undef ARDUINOTFT`

`#undef ARDUINOVGA`

`#define ARDUINOEEPROM`

`#undef ARDUINOSD`

`#undef ESPSPIFFS`

`#undef ARDUINORTC`

`#undef ARDUINOWIRE`

`#undef ARDUINORF24`

`#undef STANDALONE`

The BASIC interpreter code has quite a few device drivers and heuristics for typical hardware configurations build in. The macros in this section of the code steer these heuristics. In standard hardware configurations they should work without further chances of the code. 

* USEPICOSERIAL: use the picoserial library for serial communications on Arduino 168 and 328 based platforms. Save memory and flash. Good for small systems. Doesn't work on MEGA and doesn't make sense on 32 bit platforms. 
* ARDUINOPS2: use a PS2 keyboard, there are standard pins defined for this which can be changed in the code
* ARDUINOPRT: activate a second serial port for printing or to connect other devices. Software Serial is used on Arduino UNO and Nano with some standard pins, DUE and MEGA use the existing second UART channel
* DISPLAYCANSCROLL: this setting is relevant in combination with the display definitions. In essence, it creates a screen buffer and handles refresh of displays.
* ARDUINOLCDI2C: connect a display using the I2C port, supports 4x20 displays, can be adapted 2x16 or other dimensions.
* LCDSHIELD: support for the standard LCD shield, buttons and display functions are available in BASIC
* ARDUINOTFT: support of a SD1963 TFT display and CTE TFT shield for Arduino DUE and MEGA 256 including optionally the SD cards in the shield or display
* ARDUINOVGA: ESP32 VGA display with the TTGO VGA card version 1.4
* ARDUINOEEPROM: EEPROM support including external EEPROMS in real time clocks, can remain activated even if there is no EEPROM
* ARDUINOSD: SD card filesystem support for Arduino MEGA 265, DUE, ESP8266 and ESP32. Low memory boards like the UNO and NANO are not supported.
* ESPSPIFFS: SPIFFS filesystem support for the build in filesystem of an ESP8266 or ESP32. Cannot be used together with ARDUINOSD. You can have one or the other.
* 


### LCDSHIELD, ARDUINOI2CLCD and ARDUINOTFT

Displays can be connected and used as output devices with basic terminal functions. 16*2, 20*4 LCD displays are supported by default. They use the lcd and i2c libraries. TFT screens can be added using the UTFT library. All displays are driven by one generic display driver.

### ARDUINOEEPROM 

Activates the EEPROM code. Saving and loading files from EEPROM is possible and an EEPROM array can be used to store data permanently. 

### SD card filesystems ARDUINOSD

SD cards shields can be connected using the sd fat libraries.

### Serial printers ARDUINOPRT

Activates the serial printer features on Serial1. 
