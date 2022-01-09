![DUE Standalone system](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4228.png?raw=true)

# Build a standalone computer with a TFT display and an Arduino DUE

While the display based computer in project 3 is nice and easy to build from standard components at virtually no costs, the small display limits its usefulness. When I had completed this project I felt that I needed a bigger screen for a real computer. There is a large number of TFT display on the market but running then on an Arduino is not as easy and standardised as the LCD version.

## What do you need?

* Arduino DUE or Mega 2560 
* USB Cable to connect it to your computer
* a working Arduino IDE on your computer
* a UTFT supported LCD displays and a TFT shield suitable for your computer
* a breadboard 
* a PS2 connector socket and a PS2 keyboard 
* the UTFT library from http://www.rinkydinkelectronics.com/library.php?id=51

### A word on selecting the display 

Buying the right display can be a bit tricky. There are many on the market with varying quality of library support. I chose a 7 inch SSD1936 compatible 800*480 screen. It can be used with the UTFT library. To connect it to an Arduino Mega or DUE a shield is needed. DUE and Mega shields differ because of the different layout of the SPI pins in both Arduinos.

![First prototype](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4020.png)

[7 inch shield on Amazon.](https://www.amazon.de/gp/product/B0749JVKRC/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)

Best consult the UTFT library manual before buying a display.

There is one more important point when you use the TFT shield for DUEs. In the library folder of UTFT (UTFT/hardware/arm) you need to edit HW_ARM_defines.h and uncomment `#define CTE_DUE_SHIELD 1`. 

## What to do?

### Prepare the TFT shield and the TFT

The TFT shield will cover the upper side of the Arduino completely. No additional wires can be connected easily. There are no prototype boards on the market that work with a shield. For this reason I soldered a few wires to the shield to get access to power.

![DUE shield prepared](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4286.png)

The blue wire is GND, the white wire is +5V and the green wire is +3.3V. There wire can be connected to a breadboard at the base of the display to provide power for the keyboard and additional devices. 

My DUE shield as an own SD card slot. An old 2 GB SD card formated with a FAT filesystem serves as mass storage. 

Turning around the shield you see an important detail

![DUE shield backside](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4287.png)

DUE shields have a SPI connector in the middle of board. Unlike the MEGA 256 the SPI bus of a DUE cannot be accessed from pins 50-53. It is only reachable through the middle SPI connector. A MEGA shield will not work on a DUE.

### Prepare the Arduino

I use pins 8 and 9 to connect the PS2 keyboard, the second serial port for the printer and the I2C pins for the optional real time clock and other peripherals. 

To get access to the pins without more soldering cables can be hooked up in the DUE before the shield is connected. 

![DUE with cables](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4284.png)

Pressing the DUE on the shield will hold the cables in place

![DUE closed](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4290.png)

The plug DUE and shield to the backside of the display

![Display back](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4289.png)

### Prepare the PS2 socket

Solder wires on your PS2 sockets following the instructions on this page https://www.pjrc.com/teensy/td_libs_PS2Keyboard.html.

If you use an Arduino MEGA 256 which is a 5V machine you are done after soldering. You can connect pin 8 of the Arduino to the clock pin of the keyboard socket and pin 9 to the data pin. Power for the keyboard comes from the GND and 5V soldered to the shield. Double check here as a wrong polarity of the power fries the keyboard.

With an Arduino DUE it would be advisable to use a level converters between keyboard and the Arduino PIN as the DUE is a 3.3V system.

![Level converters](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4288.png)

The GND and +5V pins and the connectors of the PS2 socket are wired to the 5V side of the level converters while GND, 3.3V power and the two Arduino pins go to the 3.3V side. Best mount the level converter on a breadboard behind the screen.

![TFT system backside](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4378.png)

### Upload the software

Load the UTFT library in your Arduino IDE from the website. Also make sure that you have the actual patched version of the PS2 library (see links below). If you plan to add a clock you should also download the uRTCLib and uEEPROMLib.

Load the BASIC interpreter in the Arduino IDE and set all language features.

`#define HASAPPLE1`

`#define HASARDUINOIO`

`#define HASFILEIO`

`#define HASTONE`

`#define HASPULSE`

`#define HASSTEFANSEXT`

`#define HASERRORMSG`

`#define HASVT52`

`#define HASFLOAT`

`#define HASGRAPH`

`#define HASDARTMOUTH`

`#define HASDARKARTS`

`#define HASIOT`

In the hardware section set 

`#undef USESPICOSERIAL `

`#define ARDUINOPS2`

`#define ARDUINOPRT`

`#define DISPLAYCANSCROLL`

`#undef ARDUINOLCDI2C`

`#undef LCDSHIELD`

`#define ARDUINOTFT`

`#define ARDUINOEEPROM`

`#define ARDUINOSD`

`#undef ESPSPIFFS`

`#define ARDUINORTC`

`#undef ARDUINOWIRE`

`#undef ARDUINORF24`

`#define STANDALONE`

Compile and upload to the Arduino DUE. Enjoy a fully featured 60kB BASIC home computer with graphics.

![Graphics demo](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4382.png)

## What's next?

## Add a real time clock

Like in the recipe of the AIM65 clone a DS3231 can be used to add EEPROM and a real time clock to the home computer

![Clock module](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4375.png)

Power the module with the 3.3V power line and connect it to the prepared SDA and SCL wires.

## More stuff to come 
 
Examples on how to use the software.

## Libraries used 

* https://github.com/PaulStoffregen/PS2Keyboard
* http://www.rinkydinkelectronics.com/library.php?id=51
* https://github.com/Naguissa/uRTCLib
* https://github.com/Naguissa/uEEPROMLib
