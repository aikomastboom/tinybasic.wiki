## The big picture

All this is for 16  bit code. Using a different number_t changes a lot.

## Table of memory use 

Stack including stack pointer: 32 bytes

Input buffer and pointer to it: 74 bytes

Keyword buffer for progmem access: 8 bytes

Variable storage: 52 bytes

Program storage control: 10 bytes

FOR loop stack: 34 bytes

GOSUB stack: 10 bytes

Arithmetic variables: 8 bytes

Token and erros: 4 bytes

Intepreter state: 1 byte

Random number generator: 2 bytes

String/Array heap control: 2 bytes.

Output flag: 1 byte.

This sums up to 234 bytes of interpreter memory with the default settings of maximum GOSUB and FOR stack of 4 levels, arithmetic stack depth of 15 and an input buffer of 72 characters. 

The serial I/O code with need another 184 bytes of memory as it has its own input and output buffers. 

If serial communication is used the naked interpreter needs 418 bytes plus the basic memory defined in MEMSIZE. Default value is 1024. There is enough space on an Arduino UNO for 1 kB of BASIC memory. 

If picoserial is used from [https://github.com/gitcnd/PicoSerial/](https://github.com/gitcnd/PicoSerial/) another 150 bytes of memory can be saved. The code activated by defining `USEPICOSERIAL` uses existing buffers instead of creating new ones. 

Please ignore the warning of the IDE on low memory for local variables. As most things are done with global variable the local variable stack is small. The biggest memory consumption on local variable comes from the expression function. It is recursive with a fairly high call depth as logical and arithmetic functions are evaluated by one parser. Calling from the top `expression()` to the lowest level `factor()` needs 8 calls i.e. return addresses. 

## Maximum BASIC memory

Theoretical maximum memory is 32kB as some of the objects used in program storage are signed 16 bit variables. Only on esp8266 there would be enough space for more memory. 

## Program memory

With all features included (FOR/NEXT, GOSUB, DUMP, RND/SQR, EEPROM, LCD) and the standard serial code linked the Arduino code uses 15.5 kB. It is too big for a 168 but fits nicely into an Uno. The optional features can be switched off to save memory

EEPROM: 834 bytes

FOR/NEXT: 804 bytes

LCD: 712 bytes

GOSUB: 144 bytes

DUMP: 130 bytes

The fully reduced executable needs 12.6 kB. This is still too large for an Attiny. 

Using Picoserial saves another 504 bytes of program memory.

The main driver for code size are the Apple 1 features of string handling. They are powerful and require a complex code. 
