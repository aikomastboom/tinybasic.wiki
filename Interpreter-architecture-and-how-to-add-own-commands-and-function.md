# Interpreter Architecture 
## General Remarks

The program was written withe the intention to use as little memory as possible and to do everything "by hand" i.e. not to use any standard libraries to get the feeling of having to do things from scratch. Global variables are used as much as possible and the C call stack is avoided to control the memory consumption. 

All layer 2 functions will change the global variables. They cannot be used to store something while calling a function. 

## Key variables and their use 

_x, y_ are the 16 bit accumulators and _xc, yc_ are the 8 bit accumulators. _ir_ is a general string index pointer. _top_ is the top of program memory and _here_ is the current position of the interpreter in the code. _st_ is the state of the interpreter. It can be either _interactive_, _run_ or run from _eeprom_. There is a general input buffer _ibuffer_ with an own index _bi_ for processing input commands. A stack of integers _stack_ with a stackpointer _sp_ is used in arithemtic. It should only be accessed through _push_, _pop_ and _drop_.

## How does the interpreter work?

The key function is _nexttoken()_. In interactive mode it reads _ibuffer_ step by step using the pointer _bi,_ does a lexical analysis and after isolation a token it returns. In run mode it calls _gettoken()_ and returns the next token from memory for program execution. If a token is found its code is returned in the global variable _token_. If the token has arguments they are returned in _ir, xc and x._

For a command keyword like PRINT of a single character token like '+' only _token_ is defined after _nexttoken()_. It contains the token code for keywords and the char value for single character tokens. 

If a string is found the token code is STRING, _ir_ contains a pointer to the string with stripped '"' characters and _xc_ is the length of the string. In interactive mode _ir_ points to the input buffer and in run mode it points directly to program memory.

If a number is found the token code is either LINENUMBER or NUMBER. The value of the number is stored in _x_. 

In the function _statement()_ tokes are identified and the worker functions are called. Look for _xget()_ in the code for an example of a very simple worker function. The first thing it does is to call _nexttoken()_ and then decide what to do. If the expected token is found the workload code is executed and then _nexttoken()_ is called before leaving. Every worker function must do this because after returning to the _statement()_ loop a new token is needed to continue with the execution. 