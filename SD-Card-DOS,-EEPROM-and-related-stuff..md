## Mac and Linux

On a Mac and Linux the commands LOAD and SAVE work on the filesystem. They store a file and load it. All files are always stored as ASCII files using the internal worker function `xlist()` of the LIST command. Loading is done by calling the `storeline()` command used for adding new lines. It is essentially like typing in lines by hand. If you have an existing program the loaded on is merged line by line. Currently LOAD only works interactively but this will be fixed soon. With this LOAD behaves like CHAIN. 

## EEPROM file storage

If you compile with ARDUINOEEPROM the EEPROM can be used as a file storage. SAVE "&" deposits your program in the EEPROM if there is enough space. LOAD "&" reloads it. With the command SET 1,1 you can activate EEPROM autorun. The program stored in the EEPROM is started automatically after start of the Arduino. SET 1,0 switches off autorun. SET 1, 255 removes the program flag. The EEPROM cannot be loaded any more. The information needed for this logic is stored in the header bytes of the EEPROM. Currently the header size is 3. Don't change these bytes with PEEK and POKE unless you understand what you are doing. Autorun of an EEPROM program is done directly from the EEPROM. There is no LOAD to memory needed. An EEPROM autorun program has the entire RAM for variables. 

## Arduino SD cards

If you compile with ARDUINOSD the SD library is loaded. The takes 12 kB of PROGMEM. LOAD and SAVE work like on Mac and Linux. In addition to this basic Apple DOS style commands CATALOG, RENAME and DELETE will be available soon. File I/O code is planned.


