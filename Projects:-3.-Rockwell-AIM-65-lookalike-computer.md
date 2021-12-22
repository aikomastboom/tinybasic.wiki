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

![Small computer](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_0128.png)

**Early prototypes**

![Playing with displays and keyboards](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_3846.png?raw=true)

## The story

The Rockwell AIM 65 was one of the early 6502 based computers of the 70s. It had a 20 character display, a little thermo printer and a fairly big keyboard. Standard memory was 1k or 4k. More details can be found [on the "old computers" page.](http://oldcomputers.net/AIM-65.html) A lot of software was available on ROM. I never had an AIM 65 but I always liked the barebone look of it:

![AIM 65](https://github.com/slviajero/tinybasic/blob/main/docs/img/Aim-65.jpeg)


## What to do?

### Prepare the prototype shield

Solder the PS2 keyboard socket on the outer side of the prototype shield. Then connect the wires. My layout is to use pin 2 of the Arduino for the PS2 clock and pin 3 for the PS2 data line. Pinouts and instruction can be found following this link https://www.pjrc.com/teensy/td_libs_PS2Keyboard.html. My very messy experimental prototype looks like this

![Messy](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4296.png)

Please make sure that you get the pinout right. PS2 keyboard can be fried easily with the wrong polarity. Download the PS2 library from the URL above or via the Arduino library manager. I use version 2.4.0 in Stefan's basic. 

### Mount and connect the LCD display

Stefan's BASIC supports I2C and directly attached 20*4 LCD displays. For my first prototype I used a raw display with a parallel interface which leads to a lot of cables and breadboards. I2C is the better option.

Connect the I2C and voltage wires to the Arduino. I used a small breadboard because I want to use the I2C interface not only for the display but also for the other sensors. 

### Mount and connect the LCD display

Stefan's BASIC supports I2C and directly attached 20*4 LCD displays. For my first prototype I used a raw display with a parallel interface which leads to a lot of cables and breadboards. I2C is the better option.

Connect the I2C and voltage wires to the Arduino. I used a small breadboard because I want to use the I2C interface not only for the display but also for the other sensors. 

![I2C Display](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4305.png)

The upper two connectors are ground and 5V. This goes to the prototyping shield and the respective sockets. SDA and SCL are connected to PINs 20 and 21 of the Arduino MEGA.




