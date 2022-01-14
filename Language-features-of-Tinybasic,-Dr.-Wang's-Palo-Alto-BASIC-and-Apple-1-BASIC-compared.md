Stefan's Tinybasic implements the full language definitions of the legendary  [Palo Alto BASIC](https://github.com/slviajero/tinybasic/wiki/Unforgotten---Dr.-Wang's-Palo-Alto-BASIC) from 1976 Dr. Dobbs Magazine and the full [Apple Integer BASIC ](https://github.com/slviajero/tinybasic/wiki/The-original-Apple-1-BASIC-manual). 

The interpreter was originally intended just to have Palo Alto and Apple 1 BASIC features. It has grown since then and is approaching now the full Dartmouth language set plus some weird add ons. 

## Main differences to Palo Alto BASIC  
* \# is replaced by <>. 
* (Almost) all commands can be executed interactively.

## Main differences to Apple 1 BASIC
* \# is replaced by <>.
* The AUTO and DEL editor commands are not implemented (yet).
* HIMEM and LOMEM exist as constants but cannot be assigned.
* String variables can be two letter like arrays and conventional variable.
* Apple integer BASIC had an odd feature. Using an array or string variable without subscripts would evaluate to the first element of the object. This has been removed. 
* Strings autocreate to size 32 if not dimensioned conforming with ECMA standard
* Arrays autocreate to size 10 if not dimensioned conforming with ECMA standard

## Concepts taken over from one of the two which are unusual for a modern BASIC interpreter
* The @() array from Palo Alto has been ported. This array allows access to the free memory as one big array. 
* Steve Wozniak's string and substring syntax has been implemented (see the Apple 1 manual for details). It is an elegant way of dealing with strings at the price of making string arrays impossible.
* The TAB statement has been implemented from Apple Integer BASIC to print tables. 
* GOTO LINENUMBER switches on RUN mode.

## Addons which are neither in Palo Alto nor in Apple 1 BASIC are
* FRE(-1) is the length of the EEPROM (if the system has one).
* PEEK and POKE for negative values access the EEPROM.
* SQR() calculates an integer square root.
* Arduino I/O functions implemented. 
* @$ is a string variable containing the input buffer. 
* @E() is an array accessing the EEPROM of an Arduino as one single array just like @() does on Palo Alto BASIC.

## Features changing Dartmouth language behaviour
* When READ has read the last DATA item the next READ always returns 0 and @S is set to 1. No error is thrown.

## Palo Alto BASIC Language set:

PRINT, LET, INPUT, GOTO, GOSUB, RETURN, IF, FOR, TO, NEXT, STOP, LIST, NEW, RUN, ABS, RND, SIZE, REM, static Variables A-Z, @()

## Apple Integer BASIC add ons:

NOT, AND, OR, LEN, SGN, PEEK, DIM, CLR, SCR, LOMEM, HIMEM, TAB, THEN, POKE, dynamic variables A-Z[0-9], strings A-Z, arrays A-Z[0-9]

## Stefan's add ons

SQR, FRE, DUMP, SAVE, LOAD, GET, PUT, SET, string names A-Z[0-9], Arduino I/O AWRITE, AREAD, DWRITE, DREAD, PINM, DELAY, MILLIS, PUSLEIN, @E() EEPROM array, @$ string, INT, special variables @D(), @X, @Y for display access, @C as GET synonym for the default character stream, @S as error status.

## Floating point add ons

SIN, COS, TAN, ATAN, POW, EXP, LOG

## DARTMOUTH BASIC add ons

DATA, READ, RESTORE, ON .. GOTO/GOSUB, DEF FN

## Graphics for TFT displays

COLOR, PLOT, LINE, RECT, FRECT, CIRCLE, FCIRCLE

([look here for more on graphics and the TFT display](https://github.com/slviajero/tinybasic/wiki/TFT-and-LCD-displays-with-BASIC))

## DARKARTS add ons - things that don't really belong into a BASIC

EVAL, MALLOC, FIND

ITER (iterables and streams not yet implemented)

## IoT addons 

OPEN and CLOSE open Wire and RF2401 connections. AVAIL to check the streams (more to come here).

## File system commands

OPEN, CLOSE, DELETE, CATALOG

## ECMA BASIC standards

Among the forgotten things around BASIC is the ECMA standard of a minimal BASIC from 1978  https://github.com/slviajero/tinybasic/blob/main/misc/ECMA-55_1st_edition_january_1978.pdf. It was am effort to generate a standard BASIC when Microsoft had already set the de facto standard. I still find the document interesting. My BASIC implements the ECMA 55 standard with the following exceptions.

- Arrays can only be one dimensional and have to be DIMed. 
- Arrays always start at 1. No OPTION BASE mechanism. 
- String variable initialize to a fixed length of 32 and not 18.
- Error handling is much more tolerant than the ECMA standard recommends.

There is a newer standard ECMA 116 https://www.ecma-international.org/wp-content/uploads/ECMA-116-1st-edition-June-1986.zip which contains quite a few interesting idea as well. 



 

