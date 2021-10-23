## The big picture

All this is for 16  bit code. Using a different number_t changes the memory consumption of some of the structures.

## Table of memory use 

Stack including stack pointer: 32 bytes

Input buffer and pointer to it: 94 bytes

Keyword buffer for progmem access: 32 bytes

Variable storage: 52 bytes

Program storage control: 10 bytes

FOR loop stack: 34 bytes

GOSUB stack: 10 bytes

Arithmetic variables: 8 bytes

Token and erros: 4 bytes

Intepreter state: 1 byte

Random number generator: 2 bytes

String/Array heap control: 2 bytes.

Input/Output flags: 4 byte.

plus some helpers.

This sums up to 300 bytes of interpreter memory with the default settings of maximum GOSUB and FOR stack of 4 levels, arithmetic stack depth of 15 and an input buffer of 92 characters. 

The serial I/O code with need another 184 bytes of memory as it has its own input and output buffers. 

If serial communication is used the naked interpreter needs 418 bytes plus the basic memory defined in MEMSIZE. There is enough space on an Arduino UNO for 1 kB of BASIC memory. 

If picoserial is used from [https://github.com/gitcnd/PicoSerial/](https://github.com/gitcnd/PicoSerial/) another 150 bytes of memory can be saved. The code activated by defining `USEPICOSERIAL` uses existing buffers instead of creating new ones. 

Please ignore the warning of the IDE on low memory for local variables. As most things are done with global variable the local variable stack is small. The biggest memory consumption on local variable comes from the expression function. It is recursive with a fairly high call depth as logical and arithmetic functions are evaluated by one parser. Calling from the top `expression()` to the lowest level `factor()` needs 8 calls i.e. return addresses. 

## Maximum BASIC memory

Theoretical maximum memory is 64 kB if address_t is defined as a 16 bit quantity. Defining address type as a 32 bit quantity increases this into the MB range.

## Program memory

Several flags control the interpreter features and size. 

`#define HASFORNEXT`

`#define HASGOSUB`

`#undef HASDUMP`

`#undef HASAPPLE1`

`#define HASARDUINOIO`

`#undef HASFILEIO`

`#undef HASTONE`

`#undef HASPULSE`

`#undef HASSTEFANSEXT`

`#define HASERRORMSG`

`#define HASVT52`

`#undef HASFLOAT`

`#define USESPICOSERIAL`

`#define ARDUINOEEPROM`

`#define USESPICOSERIAL`

`#undef ARDUINOEEPROM`
 
`#undef ARDUINOPS2`

`#undef ARDUINOPRT`

`#undef DISPLAYCANSCROLL`

`#undef ARDUINOLCDI2C`

`#undef LCDSHIELD`

`#undef ARDUINOTFT`

`#undef ARDUINOSD`

The minimal configuration would be to undefine all of them and define USEPICOSERIAL. This generates a plain Palo Alto BASIC which has no knowledge of any Arduino feature. Code size on an Arduino Diecimila is 10182 bytes. You will be able to use 512 bytes of RAM for BASIC. Adding GOSUB and FOR NEXT capabilities increases the code size to 11240 bytes. This is about the user experience you got when you loaded your Palo Alto BASIC interpreter on an ALTAIR or IMSAI 8080 computer back in 1975 if you could afford the 2k memory extension (in 1975 memory was really expensive - see https://en.wikipedia.org/wiki/Altair_8800 for more). 

Activating ARDUNINOIO and ARDUINOEEPROM makes the system a useful BASIC programmed microcontroller. 13314 bytes of memory are used on an Diecimila with the 168 chip. Analog and digital IO is possible now and programs can be saved on the EEPROM. This is way more a ALTAIR could do back then. 

If you have a LCDSHIELD you could even try to set the LCDSHIELD code keeping DISPLAYCANSCROLL undefined. Currently the code compiles to a 14332 byte executable and you still can use it on an ATMEGA 168. The LCD can be used know and button input is possible. 

This is all you can do with a Diecimila. 

If you use BASIC on an UNO you could activate the HASAPPLE1. Without the LCDSHIELD this compiles to an executable of 15808 bytes. This is 2.5 k larger than the Palo Alto BASIC code. You get strings and arrays, two character variables and dynamic memory allocation for it. 1280 bytes of BASIC memory are safely possible on an UNO. 

Defining HASSTEFANSEXT adds the SQR, FRE and USR functions for the price of 1 k program memory. HASDUMP activates the memory dump function which is useful for debugging. HASTONE and HASPULSE switch on more Arduino IO functions. HASFILEIO is a minimal DOS like command set. All features activated add up to 19 kb flash on an UNO.

The really memory hungry extensions are ARDUINOTFT with 18 k of flash memory for the UTFT library and ARDUINOSD with 11 kb of flash. These extensions are best used on the larger boards like the Arduino Mega 2560 which I used as a standalone computer.

Another memory hungry feature is floats. HASFLOATS activates the floating point support. It costs approximately 7 kB on an UNO. As a side remark, this shows how memory efficient the programmers in the 70s worked with their all assembler code. The first floating point BASIC interpreters used 8kB of memory for the entire program.

HASVT52 switched on vt52 terminal support. 

Both floats and vt52 is still under development.






