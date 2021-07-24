# Interpreter Architecture 
## General Remarks

The program was written withe the intention to use as little memory as possible and to do everything "by hand" i.e. not to use any standard libraries to get the feeling of having to do things from scratch. Global variables are used as much as possible and the C call stack is avoided to control the memory consumption. 

All layer 2 functions will change the global variables. They cannot be used to store something while calling a function. 

## Key variables and their use 

_x, y_ are the 16 bit accumulators and _xc, yc_ are the 8 bit accumulators. _ir_ is a general string index pointer. _top_ is the top of program memory and _here_ is the current position of the interpreter in the code. _st_ is the state of the interpreter. It can be either _interactive_, _run_ or run from _eeprom_. There is a general input buffer _ibuffer_ with an own index _bi_ for processing input commands. A stack of integers _stack_ with a stackpointer _sp_ is used in arithemtic. It should only be accessed through _push_, _pop_ and _drop_.

## More to come 