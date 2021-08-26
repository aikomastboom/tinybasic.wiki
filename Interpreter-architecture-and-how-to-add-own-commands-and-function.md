# Interpreter Architecture 
## General Remarks

The program was written withe the intention to use as little memory as possible and to do everything "by hand" i.e. not to use any standard libraries to get the feeling of having to do things from scratch. Global variables are used as much as possible and the C call stack is avoided to control the memory consumption. 

All layer 2 functions will change the global variables. They cannot be used to store something while calling a function. 

## Key variables and their use 

_x, y_ are the 16 bit accumulators and _xc, yc_ are the 8 bit accumulators. _z_ is a 16/8 bitt accumulator used for type conversions. _ir_ and _ir2_ are general string index pointer. _top_ is the top of program memory and _here_ is the current position of the interpreter in the code. _st_ is the state of the interpreter. It can be either _interactive_, _run_ or run from _eeprom_. There is a general input buffer _ibuffer_ with an own index _bi_ for processing input commands. A stack of integers _stack_ with a stackpointer _sp_ is used in arithemtic. It should only be accessed through `push()`, `pop()` and `drop()`.

## How does the interpreter work?

The key function is `nexttoken()`. In interactive mode it reads _ibuffer_ step by step using the pointer _bi,_ does a lexical analysis and after isolation a token it returns. In run mode it calls `gettoken()` and returns the next token from memory for program execution. If a token is found its code is returned in the global variable _token_. If the token has arguments they are returned in _ir, xc, yc, x_.

For a command keyword like PRINT of a single character token like '+' only _token_ is defined after `nexttoken()`. It contains the token code for keywords and the char value for single character tokens. 

If a string is found the token code is STRING, _ir_ contains a pointer to the string with stripped '"' characters and _xc_ is the length of the string. In interactive mode _ir_ points to the input buffer and in run mode it points directly to program memory.

If a number is found the token code is either LINENUMBER or NUMBER. The value of the number is stored in _x_. 

In the function _statement()_ tokes are identified and the worker functions are called. Look for _xget()_ in the code for an example of a very simple worker function. The first thing it does is to call `nexttoken()` and then decide what to do. If the expected token is found the workload code is executed and then `nexttoken()` is called before leaving. Every worker function must do this because after returning to the `statement()` loop a new token is needed to continue with the execution. 

## How to add an own command?

First you need to define a token in the initial section of the program. It is a signed char value and they have to be subsequent integers. Pick the next free integer and define a constant. The line should look like this 

`#define TMYCOMMAND -69`

After this you need to define the keyword in the keywords section. This would look like this

`const char smycommand[]    PROGMEM = "MYCOMMAND";`

This string has to be added at the end of _const char* const keyword[]_. The order of the keyword matters. The token value is the index of the array. 
 
After including your keyword here you should increase the constant _NKEYWORDS_ by 1.

Now the interpreter recognises the keyword and tokenises it properly. 

Define a worker function `xmycommand()` which does whatever needs to be done. Don't forget to call `nexttoken()` before exiting the worker function. Errors are passed to the statement loop and other function by calling the `error()` function. Error values must be used here as error codes. Errors are always triggered where they are found first. All calling functions must return on error without further access to the stack as `error()` clears it.

After this you can add the command to the statement loop by adding a case statement for your token. Use the print command case statement as an example. 

## The heap

Variables are put on a heap that growth from the to the memory downward. `bmalloc` and `bfind` do this job for you. Search of a variable is done by using _xc_ and _yc_ to identify the variable and the token value to identify the type. Each variable on the heap needs at least 3 bytes for this header. For strings and arrays the header is followed by the byte length of the object while variables store the value of the integer directly. `bfind` scans the variable table using the size information. If you add commands, avoid using the heap functions directly. The set/get[variable, array, string] functions are a better ways of doing this. Use `DUMP` to see what happens if you add variables.

## The program storage

Programs are always tokenized. This means that all keywords, the line number, constants and variable names are stored as tokens. Tokens are of type _signed char_. They are followed by a number of arguments. Examples for multibyte tokens are

Constants like 13456: NUMBER LOWBYTE HIGHBYTE

Line numbers: LINENUMBER LOWBYTE HIGHBYTE

String: STRING LENGTH CHAR1 .. CHARn

Variable: VARIABLE CHAR1 CHAR2

Array: ARRAYVAR CHAR1 CHAR2 ( expression )

Stringvariable: STRINGVAR CHAR1 CHAR2




