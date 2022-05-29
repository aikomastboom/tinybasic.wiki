## What do need?

* an Arduino UNO or MEGA
* a standard LCD 16*2 shield with buttons, mine is from [SainSmart](https://www.sainsmart.com/products/1602-lcd-module-v3-display-with-keypad) 
* a USB Cable to connect it to your computer
* the working Arduino IDE on your computer
* the Arduino LiquidCrystal library https://www.arduino.cc/en/Reference/LiquidCrystal

![The UNO and the shield](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4211.png?raw=true)

## What to do?

Load the interpreter like in [Project 1](https://github.com/slviajero/tinybasic/wiki/Projects:-1.-Getting-started-on-Arduino). Use the settings of this project for the language features but add

`#define HASVT52`

Change the definitions in `hardware-arduino.h` section to

`#define LCDSHIELD`

`#define DISPLAYCANSCROLL`

This activates the display driver and the hardware code for the LCD shield. Compile and upload the script.

A simple, single file version for this configuration would be https://github.com/slviajero/tinybasic/tree/main/TinybasicAVRLCD. 

## Try it out!

### "Hello World"

Connect to the Arduino with the Serial Monitor or CoolTerm. Enter 

`print &2, "hello world"` 

and look on the display. It should display the string in the upper left corner of the display. 

![Hello World](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_5003.png)

The modifier `&2` redirects the output of the print command to the display. With the settings above the display can be accessed as a mini terminal, capable of scrolling and a few terminal commands. Type 

`put &2, 12`

to clear the display screen. 12 is the ASCII code of Form Feed and is used to clear the screen.

### Keypad function

Type in the code 

`10 PUT &2, 12`

`20 PRINT &2,"LCD shield test"`

`30 PRINT &2,"Key code: ";`

`40 @X=10:@Y=1`

`50 GET &2,A`

`60 IF A<>0 THEN PRINT &2,A;`

`70 DELAY 10`

`80 GOTO 30`

or upload it to the Arduino with CoolTerm using [shield.bas](https://github.com/slviajero/tinybasic/blob/main/examples/12systems/shield.bas). Type `RUN` to start the program then press one of the shield keys. The key code is displayed in the second line. 

![Shield test output](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4271.png)

The keys are mapped to single character ASCII values - select = 's', right ='r', left = 'l', up = 'u' and down = 'd'. `GET &2, A` returns these values into the variable A whenever the key is pressed and 0 if no key is pressed. 

This code uses the special variables `@X` and `@Y` to position the cursor. They contain the horizontal and vertical position of the cursor starting at 0 and can be read or assigned by the program. 

### Display buffer array

Type in the following code or download it from this link [dispbuf.bas](https://github.com/slviajero/tinybasic/blob/main/examples/12systems/dispbuf.bas) then type `RUN`. 

`10 PUT &2, 12`

`20 X=0: Y=0`

`30 P=X+16*Y+1`

`40 @D(P)="X"`

`50 GET &2, A : IF A=0 THEN 50`

`60 A$=A`

`70 @D(P)=" "`

`80 IF A$="4" AND Y>0 THEN Y=Y-1`

`90 IF A$="3" AND Y<1 THEN Y=Y+1`

`100 IF A$="1" AND X>0 THEN X=X-1`

`110 IF A$="2" AND X<15 THEN X=X+1`

`120 IF A=10 GOSUB 200`

`130 DELAY 300`

`140 GOTO 30`

`200 PRINT "Selected", X, Y`

`210 DELAY 500`

`220 RETURN`

You can move around the 'X' symbol with the keys. Pressing select outputs the position of the symbol on the screen.

![Display buffer text](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4272.png)

The code uses the display buffer array `@D()`. Writing to it displays a character directly on the screen. `@D()`starts at array subscript one and counts cells from left to right and top to bottom. Note how the program converts strings to integers in line 40 and 60. In assignments strings yield the ASCII code of the first character as their integer values. This only works in assignments or on the right hand side of integer expressions. 

The program has the typical structure of Arduino sketches - line 10 and 20 are setup(), lines 30 to 140 are the loop and lines 200 to 220 are a function.

## The stopwatch

![Stopwatch](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4223.png?raw=true)

An example for a standalone program is the stopwatch.

`100 REM "A little stopwatch using the 16*2 shield"`

`200 REM "The setup()"`

`210 D=0: T=0: U=0: S=0: C=0`

`220 PUT &2,12 : PRINT &2;"Time = ";`

`230 GOSUB 600`

`300 REM "The loop()"`

`320 GET &2,A`

`330 IF A=10 AND C=0 THEN C=A: GOTO 400`

`340 IF C=10 AND A=0 THEN C=0`

`350 IF A=49 THEN 500`

`360 DELAY 10`

`370 IF S=1 THEN T=MILLIS(10)-D`

`380 IF T<>U THEN U=T: GOSUB 600`

`390 GOTO 300`

`400 S=(S+1)%2:IF S=1 THEN D=MILLIS (10)`

`499 GOTO 300`

`500 END`

`600 @Y=0:@X=8:PRINT &2;"       ";`

`605 @Y=0:@X=8:PRINT &2;T;`

`610 RETURN`

Download the program [stopw.bas](https://github.com/slviajero/tinybasic/blob/main/examples/12systems/dispbuf.bas) and load it into the Arduino with CoolTerm.

Then type `SAVE : SET 1,1` to activate autorun from the EEPROM. Powering up the Arduino from an external power source like a little power bar makes it a standalone stopwatch.



