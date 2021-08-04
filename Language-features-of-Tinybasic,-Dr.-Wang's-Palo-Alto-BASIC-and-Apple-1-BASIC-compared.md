Tinybasic implements the full language definitions of the legendary  [Palo Alto BASIC](https://github.com/slviajero/tinybasic/wiki/Unforgotten---Dr.-Wang's-Palo-Alto-BASIC) from 1976 Dr. Dobbs Magazine and the full [Apple 1 BASIC ](https://github.com/slviajero/tinybasic/wiki/The-original-Apple-1-BASIC-manual) as much as it makes sense on an Arduino or another modern platform. 

Main differences to Palo Alto BASIC are 
* SIZE is replaced by FRE(0). 
* STOP is replaced by END. 
* \# is replaced by <>. 
* The language is tokenising all programs.
* (Almost) all commands can be executed interactively.

Main differences to Apple 1 BASIC are
* The AUTO and DEL editor commands are not implemented (yet).
* SCR is replaced by NEW. 
* HIMEM and LOWMEM are useless on an Arduino and are not ported.

Concepts taken over from one of the two which are unusual for a modern BASIC interpreter are
* The @() array from Palo Alto has been ported. This array allows access to the free memory as one big array. 
* Steve Wozniak's string and substring syntax has been implemented (see the Apple 1 manual for details).
* The TAB statement has been implemented from Apple 1 BASIC to print tables. 
* GOTO LINENUMBER switches on RUN mode.

Addons which are neither in Palo Alto nor in Apple 1 BASIC are
* FRE(-1) is the length of the EEPROM (if the system has one).
* PEEK and POKE for negative values access the EEPROM.
* SQR() calculates an integer square root.
* Arduino I/O functions implemented. 



