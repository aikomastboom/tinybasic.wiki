# Build a standalone computer from Arduino standard components

## What do you need?

* Arduino Mega 2560 
* USB Cable to connect it to your computer
* a working Arduino IDE on your computer
* I2C ready 20*4 LCD display
* a small breadboard and a small prototype shield for Arduino UNOs and MEGAs
* a PS2 connector socket and a PS2 keyboard 

**How I build it now** 

![The boards.](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4306.png)

**Early prototypes**

![Playing with displays and keyboards](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_3846.png?raw=true)

## The story

The Rockwell AIM 65 was one of the early 6502 based computers of the 70s. It had a 20 character display, a little thermo printer and a fairly big keyboard. Standard memory was 1k or 4k. More details can be found [on the "old computers" page.](http://oldcomputers.net/AIM-65.html) A lot of software was available on ROM. I never had an AIM 65 but I always liked the barebone look of it:

![AIM 65](https://github.com/slviajero/tinybasic/blob/main/docs/img/Aim-65.jpeg)


## What to do?

### Prepare the prototype shield

Solder the PS2 keyboard socket on the outer side of the prototype shield. Then connect the wires. My layout is to use pin 2 of the Arduino for the PS2 clock and pin 3 for the PS2 data line. Pinouts and instruction can be found following this link https://www.pjrc.com/teensy/td_libs_PS2Keyboard.html. My very messy experimental prototype looks like this

![Messy](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4296.png)

Please make sure that you get the pinout right. PS2 keyboard can be fried easily with the wrong polarity. Download the PS2 library. 

Paul Stoffregen's PS2 library is supplied through the Arduino IDE for download. The latest version is 2.4. **This library has a bug in handling keymaps with altgr key like German.** I fixed the bug in my fork if the library https://github.com/slviajero/PS2Keyboard. Paul has included the fix also in his source but the code from the Arduino IDE still may be the old one.

### Mount and connect the LCD display

Stefan's BASIC supports I2C and directly attached 20*4 LCD displays. For my first prototype I used a raw display with a parallel interface which leads to a lot of cables and breadboards. I2C is the better option.

Connect the I2C and voltage wires to the Arduino. I used a small breadboard because I want to use the I2C interface not only for the display but also for the other sensors. 

### Mount and connect the LCD display

Stefan's BASIC supports I2C and directly attached 20*4 LCD displays. For my first prototype I used a raw display with a parallel interface which leads to a lot of cables and breadboards. I2C is the better option.

Connect the I2C and voltage wires to the Arduino. I used a small breadboard because I want to use the I2C interface not only for the display but also for the other sensors. 

![I2C Display](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4305.png)

The upper two connectors are ground and 5V. This goes to the prototyping shield and the respective sockets. SDA and SCL are connected to PINs 20 and 21 of the Arduino MEGA.

### Put everything together and upload the software.

Put the prototype board on the Mega, plug in the PS2 keyboard and the USB cable. I mounted everything on a plywood board screwing the MEGA on its little plastic bed on the board.

Load the BASIC interpreter into the ARDUINO IDE and set the following language settings

`#define HASAPPLE1`

`#define HASARDUINOIO`

`#define HASFILEIO`

`#define HASTONE`

`#define HASPULSE`

`#define HASSTEFANSEXT`

`#define HASERRORMSG`

`#define HASVT52`

`#define HASFLOAT`

`#undef HASGRAPH`

`#define HASDARTMOUTH`

`#define HASDARKARTS`

`#define HASIOT`

Only HASGRAPH is undefined, all other features are included. The MEGA has more than enough flash for the full BASIC language set.

The hardware settings should be 

`#undef USESPICOSERIAL `

`#define ARDUINOPS2`

`#undef ARDUINOPRT`

`#undef DISPLAYCANSCROLL`

`#define ARDUINOLCDI2C`

`#undef LCDSHIELD`

`#undef ARDUINOTFT`

`#define ARDUINOEEPROM`

`#undef ARDUINOSD`

`#undef ESPSPIFFS`

`#undef ARDUINORTC`

`#undef ARDUINOWIRE`

`#undef ARDUINORF24`

`#undef STANDALONE`

We want a system with EEPROM support (ARDUINOEEPROM), PS2 keyboard support (ARDUINOPS2), an I2C display (ARDUINOLCDI2C) and full scroll support of the display (DISPLAYCANSCROLL). The last setting STANDALONE causes the BASIC interpreter to use the display and the keyboard as default input and output devices after startup. Search for `#ifdef ARDUINOPS2` and `#ifdef ARDUINOLCDI2C` in the code to see the hardware settings. If you want to use a different layout modify the code in this section. The code has a German keyboard hardwired as default. Search and change the line `keyboard.begin(PS2DataPin, PS2IRQpin, PS2Keymap_German)` accordingly.

![Small computer](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_0128.png)

Enjoy typing in your first BASIC commands. 

## What's next?

### Add a printer 

There is a large number of small thermal printers on the market, all very similar to the one originally used in the AIM65.  These printer have serial TTL and RS232 interfaces. They need a lot of power and cannot be attached to the Arduino 5V lines. An additional 9V power supply with at least 2A current is needed. Specs of these printers typically look like this https://github.com/slviajero/tinybasic/blob/main/misc/ThermalprinterSpecs.pdf. Identify the right pinout can be a bit of a hassle. 

![Printer](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4315.png)

Connect the TX line of the printers serial port to the RX of Serial1 on the Arduino. This is pin 19. Connect RX of the printer to pin 18. Also connect the ground of the printer to ground on the Arduino. Power to the printer is connected to the external power supply via the separate power lines. 

Recompile the BASIC interpreter adding the setting 

`#define ARDUINOPRT`

in the hardware section of the code. This activates the Serial1 interface of the Arduino and assigns it the the BASIC device number &4. Standard baudrate is 9600 which is very common for these printers.  

`PRINT &4, "Hello World"` 

should work now. Single bytes can be sent to the printer using PUT

`PUT &4, 10`

The I/O channel works bidirectionally. 

`GET &4, A`

collects a byte from the printer. This can be helpful as the printers have bidirectional communication protocols.

## Add mass storage

In the BASIC interpreter, SD card support is activated when compiled with 

`#define ARDUINOSD`

Connect a small SD card interface 

![SD card reader](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4317.png)

to the SPI port of the Arduino. For an ATMEGA 2560 MOSI is pin 51, MISO pin 50 and CLK pin 52. I use pin 53 - the default slave select of the SPI port - to activate the SD card reader. Add a small pre formated SD card with FAT12 filesystem and you are good to go. 

This is how the entire system looks like now: 

![AIM65 with HD](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4331.png) 

Note that after boot it reports only 4096 bytes of free BASIC memory. The buffers of the SD card interface use 900 bytes. This is not surprising as the block size of SD cards is 512 byte. 

Command like `CATALOG`, `LOAD`, `SAVE` should work now once you insert a preformated SD card. Details on the file command can be found here [SD card commands](https://github.com/slviajero/tinybasic/wiki/SD-Cards,-File-commands,-EEPROM-and-related-stuff.)

## Add a real time clock

There is a number of clock modules on the market for Arduino projects. I have integrated the DS3231 library with EEPROM into the BASIC interpreter. The devices look like this

![RTC with DS3231](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4375.png)

They can be cabled to the I2C port which is also used for the display. My prototype has the clock mounted directly behind the display

![Clock](https://github.com/slviajero/tinybasic/commit/7df73149f685199f96e10bc0eb06ce751192a2e1)

I don't use the standard RTC libraries from Adafruit as they bring a lot of functionality that the BASIC interpreter has anyway. Instead of the BASIC uses uRTCLib and uEEPROMLib. Both can be downloaded in the Arduino IDE or directly from the github repos below. 

Compile the BASIC interpreter with 

`#define ARDUINORTC`

and load it into the Arduino.

A special array @T() is now available. @T(0) - seconds, @T(1) - minutes, @T(2) - hours, @T(3) - day, @T(4) - months, @T(5) - year, @T(6) - weekday, @T(7) - temperature. Except temperature all array elements are read/write. 

A little clock program using the array would look like this 

`10 CLS `

`20 PRINT @T(2);":";@T(1);":";@T(0)`

`30 PRINT @T(3);"/";@T(4);"/";@T(5)`

`40 PRINT "Temp:",@T(7)/100`

`50 DELAY 1000`

`60 GOTO 10`

The 4k EEPROM module of the clock appears as an extension to the build in EEPROM. An Arduino MEGA256 should show 8k EEPROM space after startup. The first 4k is the build in EEPROM of the microcontroller and the second block is the clock's EEROM. The clock EEPROM is very slow as all access needs to go through the wire interface. Programs stored with `SAVE "!"` to EEPROM are stored in the internal memory for faster execution time.

## More stuff to come 

I integrated RF2401 radio and I am working on Ethernet for this system to make it a small base station for IoT. 

## Libraries used 

* https://github.com/PaulStoffregen/PS2Keyboard
* https://github.com/Naguissa/uRTCLib
* https://github.com/Naguissa/uEEPROMLib
* https://nrf24.github.io/RF24/


