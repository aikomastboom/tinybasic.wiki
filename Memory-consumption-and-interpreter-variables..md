## The big picture

## Table of memory use 

Stack including stack pointer: 32 bytes

Input buffer and pointer to it: 74 bytes

Keyword buffer for progmem access: 8 bytes

Variable storage: 52 bytes

Program storage control: 10 bytes

FOR loop stack: 34 bytes

GOSUB stack: 10 bytes

Arithmetic variables: 6 bytes

Token and erros: 4 bytes

Intepreter state: 1 byte

Random number generator: 2 bytes

Output flag: 1 byte.

This sums up to 234 bytes of interpreter memory with the default settings of maximum GOSUB and FOR stack of 4 levels, arithmetic stack depth of 15 and an input buffer of 72 characters. 

The serial I/O code with need another 184 bytes of memory as it has its own input and output buffers. 
