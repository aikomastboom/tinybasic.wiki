# Build a standalone computer with VGA based on an ESP32

One of the most interesting little hardware devices currently on the market is the TTGO ESP32 VGA board. It has two PS2 connectors for a mouse and a keyboard, a VGA connector and a haedphone jack. Two GPIO pins are still usable and the SPI interface is available to connect further peripherals. 

![Hardware](https://github.com/slviajero/tinybasic/raw/main/docs/img/IMG_4231.png?raw=true)

## What do you need?

* A TTGO VGA board
* USB Cable to connect it to your computer
* a working Arduino IDE on your computer
* a PS2 keyboard 
* a VGA cable and monitor 
* a small SD card
* the FabGL library from https://github.com/fdivitto/FabGL

## What to do?

### Connect the board

Not much hardware work need to be done. The board integrates all we need. 

![TTGO specs](https://github.com/slviajero/tinybasic/blob/main/docs/img/TTGO-VGA-HW.jpeg)

(more information can be found on the manufacturers repo https://github.com/LilyGO/FabGL)

Connect the board to a VGA monitor with a VGA cable and connect the PS2 keyboard to the keyboard socket. Format the SD card with FAT16 and pug it into the SD socket. Reset the board after inserting the SD card.

### Download the software  

Load the FabGL library in your Arduino IDE from the website. It can be directly downloaded through the library menu in the Arduino IDE.

Load the BASIC interpreter from this repository in the Arduino IDE and set all language features.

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

`#undef ARDUINOPRT`

`#define DISPLAYCANSCROLL`

`#undef ARDUINOLCDI2C`

`#undef LCDSHIELD`

`#undef ARDUINOTFT`

`#define ARDUINOVGA`

`#define ARDUINOEEPROM`

`#define ARDUINOSD`

`#undef ESPSPIFFS`

`#define ARDUINORTC`

`#undef ARDUINOWIRE`

`#undef ARDUINORF24`

`#define STANDALONE`

Compile and upload to the ESP32 board and start programming BASIC.

![ESP32 VGA](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4403.png)

## What's next?

This is still an actice project. Graphics and WLAN will come next.

## Libraries used 

* https://github.com/PaulStoffregen/PS2Keyboard
* https://github.com/fdivitto/FabGL
* https://github.com/LilyGO/FabG

I have used this repo https://github.com/fg1998/ESP32-Basic-vga for ideas on how to integrate FabGL lib into a BASIC interpreter. No code from this BASIC interpreter has been used as it is based on an Palo Alto Tinybasic port with different concepts than the Apple Integer basic inspired BASIC in my repo. 
