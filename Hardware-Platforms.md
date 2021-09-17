## Arduino 

Diecimila 168 (EEPROM): 512 byte of BASIC memory - not supported any more - not enough memory.

Uno with 328P (EEPROM and LCD Shield), Nano and Nano Wifi with 328 (EEPROM, no Wifi): 1024 bytes BASIC memory.

Mega 2560 (EEPROM): 6 kB BASIC memory. 

MKR 1010 Wifi (no EEPROM, no Wifi): 28 kB BASIC memory (the MKR code is large)

Generic ESP8266 (no EEPROM, no Wifi) 32 kB BASIC memory.
(no PROGMEM on esp, not needed, we have more than enough RAM).

Picoserial only tested / implemented on 328.

Arduino DUE, 32 kb BASIC memory, no tone function.

Arduino RP2040 aka Raspberry PI Pico, generic Arduino model with 32 kb BASIC memory.

## Unix 

MacOS X with gcc

Raspberry PI / raspbian with gcc - Wiring library in preparation

## Windows

Download MINGW (https://sourceforge.net/projects/mingw/) and set the MINGW macro. MILLIS is currently not implemented on Windows. All other functions work ok.

