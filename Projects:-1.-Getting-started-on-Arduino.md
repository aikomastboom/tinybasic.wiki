# Getting BASIC up and running on an Arduino

## What do you need?

* any Arduino you still have in your box - an Uno or a Mega.
* a USB Cable to connect it to your computer
* the working Arduino IDE on your computer

![Getting started - any Arduino and a cable](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4089.png?raw=true)

## What to do?

### Download and compile the BASIC interpreter

Download the code in TinybasicArduino/TinybasicArduino.ino and import it into your Arduino IDE. Open the code and review the settings section a the very beginning of the code.

For standard 8bit AVR systems like the ones mentioned above the initial sections needs to look like this

`#undef ARDUINODUE`

`#undef RP2040`

`#undef ESP8266`

`#undef MINGW`

As a language feature section below these settings can be 

`#define HASFORNEXT`

`#define HASDUMP`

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

The hardware definition section all should be on `#undef` except for 

`#define ARDUINOEEPROM`

Compile the code with these settings and review the memory consumption. For an UNO this should be a 18 kB executable and there should be 1.3 kB of free RAM reported after compilation. Upload the code. 

### Try it out! 

Use the serial monitor of the Arduino IDE with the following settings 

* baudrate 9600 
* Newline 

The interpreter should show a startup line like 

`Stefan's Basic 1.2 Memory 1024 1024`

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

Type it in and start it with `RUN` command. The little LED on your Arduino should blink now in 1 second intervals. Sending the character '#' will interrupt the program and make the interpreter return to the command prompt. You can download the blink program here [blink.bas.](https://github.com/slviajero/tinybasic/blob/main/arduinotests/blink.bas)


