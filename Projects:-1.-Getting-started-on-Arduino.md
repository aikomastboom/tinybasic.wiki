## What do you need?

* any Arduino you still have in your box - an Uno or a Mega.
* a USB Cable to connect it to your computer
* the working Arduino IDE on your computer

![Getting started - any Arduino and a cable](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4089.png?raw=true)

## What to do?

### Download and compile the BASIC interpreter

Download the code in `TinybasicArduino` and import it into your Arduino IDE. Open the code and review the settings section a the very beginning of `TinybasicArduino.ino` and `hardware-arduino.h`.

For standard 8bit AVR systems like the ones mentioned above the initial sections needs to look like this

`#undef MINGW`

`#undef MSDOS`

As a language feature section below these settings can be 

`#define HASAPPLE1`

`#define HASARDUINOIO`

`#undef HASFILEIO`

`#undef HASTONE`

`#undef HASPULSE`

`#define HASSTEFANSEXT`

`#define HASERRORMSG`

`#undef HASVT52`

`#undef HASFLOAT`

`#undef HASGRAPH`

`#undef HASDARTMOUTH`

`#undef HASDARKARTS`

`#undef HASIOT`

The hardware definition section in `hardware.h` all should be on `#undef` except for 

`#define ARDUINOEEPROM`

Compile the code with these settings and review the memory consumption. For an UNO this should be a 20 kB executable and there should be 1.4 kB of free RAM reported after compilation. Upload the code. 

## Try it out! 

Use the serial monitor of the Arduino IDE with the following settings 

* baudrate 9600 
* Newline 

![Hello World](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_5002.png)

The interpreter should show a startup line like 

`Stefan's Basic 1.3b Memory 1024 1024`

and then prompt for input. The first number is the available RAM for BASIC, the second the available EEPROM.

Enter your first BASIC program 

`10 PRINT "HELLO WORLD"`

and run it 

`RUN`

should display "HELLO WORLD" and return to the input prompt.

Typing 

`SAVE `

will store the program into the EEPROM. You can try this out by resetting your Arduino and then reload the program with

`LOAD`

Type `LIST` to check it.

## Next steps - Arduino IO 

### The blink program

The equivalent to "Hello World" on Arduinos is the blink program. In BASIC it looks like this

`10 PINM 13,1`

`20 DELAY 1000`

`30 DWRITE 13,1`

`40 DELAY 1000`

`50 DWRITE 13,0`

`60 GOTO 20 `

Type it in and start it with `RUN` command. The little LED on your Arduino should blink now in 1 second intervals. Sending the character '#' will interrupt the program and make the interpreter return to the command prompt. You can download the blink program here [blink.bas.](https://github.com/slviajero/tinybasic/blob/main/examples/12systems/blink.bas)
 
The Arduino LED will start to blink. Sending the character '#' will interrupt the program. All other input is ignored. Typing any other character than '#' will flood the serial buffer and the interrupt character will no longer be recognised. 

The Arduino functions work pretty much as in C++. See here for the [ported commands.](https://github.com/slviajero/tinybasic/wiki/The-Arduino-IO-functions) You can try them in interactive mode. This is one of the advantages of running BASIC on an Arduino. The (almost) the entire Arduino sample library has been ported and is available in the [examples section](https://github.com/slviajero/tinybasic/tree/main/examples) of the repo.

Again, you can save your work to the EEPROM by typing `SAVE` and reload the program at a later time using `LOAD`.

### Autorun from EEPROM

If you have saved a program to EEPROM you can activate the autorun flag by typing 

`SET 1,1` 

If you reset the Arduino now using the reset button or disconnecting and connecting the power supply, the program is started automatically. No command prompt will appear. Sending '#' from the serial console will interrupt the program.

If you type 

`LIST`

now, no program will be shown. Autorun programs are not loaded to RAM but are executed directly from the EEPROM. This way, the entire RAM is available in autorun mode. 

The autorun flag can be removed by the command 

`SET 1,0`

The command prompt will appear after reset. 

There is more on this entire group of commands here ["SD Cards, File commands, EEPROM and related stuff"](https://github.com/slviajero/tinybasic/wiki/SD-Cards,-File-commands,-EEPROM-and-related-stuff.)

## Reading data

You need any analog sensor and a cable for this project. One nice example would be the photo sensor shown in the picture. It returns an analog value 1023 at absolute darkness and 0 at maximum brightness. 

![Photosensor on an UNO](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4249.png)

Connect the analog output pin of the sensor to the analog port A0 and the digital output to the digital port D2 of the Arduino. Then type in the BASIC program

`10 PINM AZERO ,0`

`20 M0=1024:M1=0`

`30 FOR I=1 TO 10`

`40 L=AREAD (AZERO )`

`50 IF M0>L THEN M0=L`

`60 IF M1<L THEN M1=L`

`70 DELAY 1000`

`80 NEXT I`

`90 PRINT "Minimum ",M0`

`100 PRINT "Maximum ",M1`

and save it to the EEPROM with `SAVE`.

Running the program will record the value of the sensor read every second for 10 times and calculate the minimum and maximum values.

`AZERO` is a constant containing the lowest analog pin A0. A1 would be `AZERO+1`. The program can be downloaded here [minmax.bas](https://github.com/slviajero/tinybasic/blob/main/examples/12systems/minmax.bas).

## Storing data

The EEPROM of the Arduino can be used to store measurement data. The sketch [eeprom.bas](https://github.com/slviajero/tinybasic/blob/main/examples/12systems/eeprom.bas) measures the average light intensity for one minute and stores the result in the EEPROM:

`10 PRINT "Previous measurement ",@E(1)`

`20 PRINT "Starting new measurement"`

`30 L=0`

`40 FOR I=1 TO 60`

`50 L=L+AREAD (AZERO )/10`

`60 DELAY 1000`

`70 NEXT `

`80 @E(1)=L/60`

`90 PRINT "Average = ",@E(1)`

After activation of the autorun feature with `SET 1,1` the Arduino can be used without a computer to measure data. The value can be read the next time the Arduino is connected to a computer. 

## Terminal programs

### Settings 

The Arduino IDE has a simple serial monitor but cannot download and upload data. Many solutions for this exist. I recommend and use Roger Meier's CoolTerm [CoolTerm.](  http://freeware.the-meiers.org) Binaries for Windows, Linux and Mac exist. The program is a full featured serial terminal. I downloaded my Mac binary from [MacUpdate](https://www.macupdate.com/app/mac/31352/coolterm).

Before connecting to the Arduino the terminal programs has to be configured in the Options menu:

![Serial Options](https://github.com/slviajero/tinybasic/blob/main/docs/img/CoolTerm1.png)

Set the port to your serial port (the same as the Arduino IDE used), the baudrate to 9600, data to 8, parity to none and stop to 1. These are the default settings of Arduino serial and Stefan's BASIC. 

In the terminal configuration page chose these options:

![Terminal Options](https://github.com/slviajero/tinybasic/blob/main/docs/img/CoolTerm2.png)

Raw mode transfers every keystroke, key emulation has to be Unix style LF. In addition to this "Handle DEL and BS" is needed to delete data in a line and "Handle FF" enables clearing the screen from BASIC. These are the minimal terminal functions in the standard BASIC language set.

The terminal settings for the use of Stefan's BASIC on an Arduino can be downloaded here: [CoolTerm settings](https://github.com/slviajero/tinybasic/blob/main/misc/stefansbasic.stc). The program is not a full features vt52/100 compatible terminal program. It offers no cursor control. 

### Uploading or downloading a program

For file upload goto the Connection menu in CoolTerm and select Send Text/ Binary File. One nice example could the the [letter guessing game](https://github.com/slviajero/tinybasic/blob/main/basicgames/letter.bas) from 101 BASIC games. It fit's into a 1k Arduino BASIC memory. Upload the program and enjoy 1975 gaming fun. 

With the current settings of CoolTerm there is no flow control. Timing problems can cause the upload to fail as BASIC on the Arduino doesn't receive characters fast enough. A simple fix would be to add small delays in the Transmit page of CoolTerm's configuration menu. A 3ms line delay does the job. 

![Delay settings](https://github.com/slviajero/tinybasic/blob/main/docs/img/CoolTerm3.png)

Alternatively one can activating XON/XOFF flow control in BASIC and in the terminal.

A program can be downloaded from the Arduino using the Capture Text/ Binary File function. After starting the capture type `LIST` and then stop the capture. Edit the file on your computer to remove the last and first line.

Alternatively, you can use the very elementary [python serial monitor](https://github.com/slviajero/tinybasic/blob/main/monitor.py) to connect to the Arduino. The serial port has to be edited in the first lines of the program. Control L and Control S are used for upload and download. 

