# Building a BASIC Interpreter 

## The idea
My attempt to create a BASIC interpreter from scratch using and minimal memory and hardware resources. The project was inspired by Steve Wozniak's statement that the Apple 1 basic interpreter was the biggest challenge in his professional life. Bill Gates also had started his career and created his fortune by writing a BASIC interpreter for the Altair microcomputer. 

The program is written in C. The C stack is not used for arithmetic or runtime purposes to keep it minimal. The interpreter uses a set of global variables, an own stack and a static memory array to emulate the low memory environment of the early microcomputers. 

Arithmetic is 16 bit integer by default on AVR, 32 bit on ESP and RP2040. It can be changed to any other value. Float is fully supported on all platforms with 32 bit accuracy. The full set of logical expresssions with NOT, AND, OR is implemented C style. Conditions are part of the arithemtic and not separate like in many BASIC dialects. This makes the call stack of the recursive descent deeper but simplifies other code. To reduce the memory footprint, an own multi purpose stack is added. 

Memory access is 8bit. For memory, stack and variable access, array logic is used and not C pointers. This allows all pointers to be integers which can be stored on the arithmetic stack if needed. An exception is string handling. 

The interpreted can be compiled with standard gcc on almost any architecture or in the Arduino IDE.

See also:
- https://en.wikipedia.org/wiki/Recursive_descent_parser
- https://rosettacode.org/wiki/BNF_Grammar
- https://en.wikipedia.org/wiki/Tiny_BASIC
- https://github.com/slviajero/tinybasic/wiki/Unforgotten:-Palo-Alto-BASIC
- https://github.com/slviajero/tinybasic/wiki/The-original-Apple-1-BASIC-manual
- https://github.com/slviajero/tinybasic/blob/main/misc/ECMA-55_1st_edition_january_1978.pdf

## Language features in a nutshell

The language is now fully compatible to Palo Alto BASIC and Apple Integer BASIC. Floating point and Dartmouth BASIC language features can be switched on. At the beginning of `basic.c` there is a section so switch on features and language sets. 

16bit, 32 bit and 64 bit arithmetic possible with the respective number ranges. 32 bit and 64 bit float is also possible. The internal typedef number_t and the compiler flag HASFLOAT controls this.

26 integer variable A-Z stored in a static array. In addition to this a heap of dynamic variables is added like in Apple 1 BASIC. Variable names can be A-Z[0-9,A-Z] for variables, strings and arrays. Array indices start with 1. Arrays can be as big as the memory permits.

An array @() gives access to the entire fre memory. (See Dr. Wang BASIC in my Wiki). On an Arduino @E() has a similar purpose. It gives access to the EEPROM.

Strings and general arrays are placed on a heap. If a string is used without dimenioning it with DIM before it is created with a default length of STRSIZEDEF which is 32. Arrays are created with a default size of ARRAYSIZEDEF which is 10. Auto dimensioning of arrays was taken from ECMA BASIC. DIM can be used to create any size of string or arrays as long as there is enough memory.

@$ is a predefined string. It is stored in the same memory location as the input buffer and overwritten on user input.

Access to the static vars A-Z, the string @$, and the array @() is approximately 30% faster than to the objects stored on the heap.

Expressions include basic arithmetic, conditions and logical operators AND, OR, NOT.

Conditions work C style as part of the expression evaluation with 0 as FALSE and all other values as TRUE.

Functions ABS, SGN, SQR, POW, RND, FRE, PEEK are implemented in the standard language set. If you compile for float SIN, COS, TAN, ATAN, LOG, EXP and INT are added.

In the integer BASIC version SQR is an approximate square root. It is exact for perfect squares with integer number types. For floats the standard C library is used.

POW is exponentiation and requires two arguments. It replaces `^`. If floats are used it is just the standard C pow. For integers it is implemented standalone.

RND is a 16 bit constant seed random number generator which always delivers the same sequence. The special variable @R is the random number seed. It can be assigned to change the random number sequence.

PEEK access to memory works in a standard way. On an Arduino, negative values of the argument access the EEPROM.

Basic statements taken from Palo Alto BASIC are PRINT, LET, INPUT, IF - THEN, GOTO, FOR - TO - STEP - NEXT - BREAK, GOSUB - RETURN, STOP.

PRINT is standard. Palo Alto BASIC's # notation for formatting is added.

TAB is a command and sends n spaces much like Apple Integer BASIC. It is not the PRINT TAB(8) command from other dialects!

LET is standard and can be ommited for assignments. 

INPUT is standard. Entering # as first character of input end the program (Arduino and Unix).

IF THEN is standard, THEN allows a line number or a statement as an argument. THEN can also be omitted. ELSE is added if HASSTEFANSEXT is set at compile time. ELSE can be at the next line of an IF.

GOTO expects an expression, evaluates it and then jumps to the line number. This is similar to the old small basic variants.

FOR TO STEP NEXT is implemented with a maximum nesting size of 4 on small controllers and 8 on bigger ones. STEP 0 is legal and generates an infinite loop. Leaving away TO and STEP is allowed and also creates an infinite loop. FOR I : NEXT can be used as a while type loop. Array elements cannot be used as control variables in FOR. 

BREAK can be used to abort a FOR loop, clearing the FOR stack. This again resembles the C break command. BREAK was not included in the old time BASIC interpreters. CONT can be used much like C continue to advance a loop.

GOSUB, RETURN work in a standard way but GOSUB accepts expressions like GOTO (it is the same function). GOSUB stack depth is 4 by default on small controllers.

Program control statements include RUN, CLR, NEW, LIST, DUMP, SAVE, LOAD. 

RUN starts the program. It can have the line number as an argument. Running programs on an Arduino can be interrupted using #. This is not implemented on Unix. 

CLR sets all variable to zero.

NEW sets all variables to zero and deletes the entire program.

LIST allows maximum 2 arguments separated by commas (beginning line, end line).

DUMP prints the memory as a decimal dump. It allows a maximum two arguments to specify the memory range.

END ends a program and preserves the interpreter state completely. It is more like STOP in standard basic. SCR is a synonym of END. END also flushed the EEPROM dummy.

CONT restarts the program where it ended, using only the here variable.

REM is a comment but behaves different than in other BASICs. The tokenizer tries to interpret the REM string which may change its format. I recommend to use string constants in REM.

SAVE "!" on an Arduino writes a program to the EEPROM, LOAD "!" reloads it. An EEPROM autorun feature is added as well.  See the page on [SD Card DOS](https://github.com/slviajero/tinybasic/wiki/SD-Cards,-SPIFFS,-File-commands,-EEPROM,-and-I-O-channels.) for more details. On a platform with a filesystem like Arduino with an SD as well as Mac, Windows, Linux LOAD "filename" and SAVE "filename" just load and save programs. Programs are stored as ASCII file. Without a parameter the default file name is "file.bas". On ESP8266 SPIFFS is used as filesystem in the internal flash allowing true single board standalone computers. If the computer has a filesystem "autoexec.bas" is auto executed at start. 
 
DWRITE, DREAD, AWRITE, AREAD, PINM, DELAY and MILLIS are the Arduino I/O functions.

Optionally PULSEIN and PLAY are supported - PLAY is the Arduino tone() function.

POKE is added to access the basic memory. Like for peek, negative values access the EEPROM.

GET reads user input. It is non blocking only on the Arduino and returns one character in an integer variable.  

PUT writes one character. Its argument is an integer. It is mostly intended for control characters. 

SET is a general command changing internal interpreter settings: implemented so far is the command group 1 trigged by set 1, x. set 1, 1 sets a program saved in EEPROM to autorun on Arduino, set 1, 0 sets the program back to normal mode, set 1, 255 removes the program flag and makes it unloadable. set 2, 1 sets the output device to the LCD display (see the LCD page for more information), set 2, 0 sets it back to serial mode. set 4, 1 activates a PS2 keyboard as input device, set 4, 0 sets this flag back to serial (see the keyboard page for details). 

USR is a function calling low level functions from BASIC. 

OPEN, CLOSE, DELETE, CATALOG are very basic file I/O functions if a filesystem driver is loaded. FDISK formats the internal ESPIFFS, LittleFS or EEPROMFS filesystems of some architectures. 

READ, DATA, RESTORE and ON GOTO/GOSUB is available following the Dartmouth standards. If the Dartmouth option is set at compile time there is also ELSE. This was never part of Dartmouth. I put it into this language set because it was easier to do.

More arcane features like a MALLOC, FIND and EVAL command are added now if the interpreter is compiled with the DARKARTS flag.

There are some network and IoT commands in preparation. NETSTAT shows the network status on an ESP8266, ESP32 and Arduino Ethernet or MKR systems. 

## Strings and Arrays

Strings are implemented Apple Integer BASIC style. See the manual in this Wiki for more details. In expressions strings can be mixed with numbers (sometimes). This is unusual. `a$=a` assigns the character value of `a` to the first element of the string. `a=a$(1)` also works. Strings can be used as character arrays. The implicit character type is signed which is not surprising as the basic type in C is `signed character`. 

Strings and arrays auto dimension when not initialized with the DIM command. This is a feature of ECMA Basic. 

Arrays can be at most two dimensional. For this the option HASMULTIDIM needs to be activated at compile time. This is test code.

## Arduino I/O: DWRITE, DREAD, AWRITE, AREAD, PINM, DELAY, and MILLIS

Syntax of the Arduino functions: 

"PINM pin, mode": mode is 0 for OUTPUT, 1 for INPUT, 2 for INPUT_PULLUP

"DWRITE pin, value": value can be 0 or 1

"A = DREAD(pin)"

"AWRITE pin, value": value can be between 0 and 255.

"A = AREAD(pin)": A can have a value between 0 and 1023.

"DELAY time": time is measured in miliseconds, maximum delay is 32 seconds. 

"MILLIS(divisor)": the milliseconds since program start divided by the argument.

"PULSEIN(pin, value, timeout)": the pulse length on a pin in 10 microsecond units. Timeout is measures in ms. The units work well with ultrasonic pulses even with only 16 bit arithmetic available (see https://www.arduino.cc/reference/de/language/functions/advanced-io/pulsein/ for further info).

The pin value is never checked for validity on the BASIC level. For all analog functions the numeric pin values need to be known. The constant AZERO is the lowest analog input pin. In general it isthe next pin after the last digital pin. On an UNO it is 14 and on a Mega it is 54. See https://www.arduino.cc/reference/de/language/functions/analog-io/analogwrite/ for more information. Other analog pins can be addressed by adding to AZERO.

## Advanced Arduino features and IoT

RF2401 drivers for remote controls, Wire access and MQTT is integrated in the BASIC interpreter. All these devices can be addressed as data streams similar to file access using the OPEN, CLOSE, PRINT, INPUT, OUT and GET commands.

The concept of output streams was taken from Enterprise BASIC, one of the more advanced BASIC dialects of the 80s.

## Arithmetic and types

The program was originally written with a 16 bit arithmetic 8 bit machine in mind. This can be changed by defining the types `number_t`, `address_t`, and changing the constant `strindexsize`. `number_t` is the arithmetic type, including the stack and variables. `address_t` controls the addressing of memory. 32 and 64 bit arithmetics have been tested on all platforms. `number_t` always as to be at least as big as `address_t`. `strindexsize` is the length of strings. Setting it to 1 creates 1 byte string code allowing a maximum string length of 255. Setting it to two changes the maximum string length to 65535. 

`number_t` can be set to a float but this should only be done through the HASFLOAT definition. Although the code is mostly number type independent, input and output functions differ for floats and numbers as basic types.

Floating point numbers currently have to be of the format number[[.]number][Enumber]. There always needs to be a leading digit. 0.2 would be a valid number but .2 is not. 

## Supported systems 

All major microcontroller platforms are supported and a wide variety of peripherals can be used with BASIC. Standalone systems buildable with BASIC range from an Arduino UNO with a LCD display to a ESP32 with SD card and VGA output. Filesystems in flash, CD card or EEPROMs is supported. Standard OLED, LCD and TFT displays can be connected. Three different network libraries are integrated.

## Weaknesses, know bugs and differences to other BASICs.

Error handling is very tolerant. Many things are allowed that should be forbidden. This is an anarchic piece of software. There are many small inconsistencies. Picoserial doesn't work on a Mega. 

Program storage is not a chained list as in many BASIC interpreters but just a list of tokens. In long programs finding a line can take a lot of time. In practice this doesn't matter. Programs on Arduinos are small and the larger systems are so fast that one can afford this overhead. 

A main difference to other BASICs is the implementation of FOR loops. Leaving out the beginning, end and step value is allowed and causes defaults 1 for the beginning, the maximum positive value for the end and 1 for the step to be used. Typical code could look like this: `FOR I : PRINT I : IF I>10 THEN BREAK : NEXT`.

Some things other BASICs to as commands have been implemented as special variables. @R is the random number seed. Setting it to any values initialises the random number generator. @R=MILLIS(1) sets it to the milliseconds since start of the program. 

There is no exponentiation operator `^` this is replaced by the POW() function. Arrays can only be one dimensional. There are no string arrays. This is done on purpose to keep the memory management extremely simple. 

## Real time properties

No garbage collector or any other time consuming background tasks are implemented in BASIC. This makes it very stable. Timing is near real time capable on AVR as well as on ESP. 


