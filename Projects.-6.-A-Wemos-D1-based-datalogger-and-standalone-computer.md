## What do you need?

* Wemos D1 R1 ESP8266 boards
* USB Cable to connect it to your computer
* a working Arduino IDE on your computer
* I2C ready 20*4 LCD display
* a datalogger shield with DS1307 real time clock and SD card reader
* an SD card
* optionally a PS2 connector socket and a PS2 keyboard 

## The story

![Wemos plus  datalogger](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4415.png)

The Wemos D1 R1 boards appeared around 2015, are based on a ESP8266 and look like an Arduino UNO. The pinout is identical to the UNO which can be misleading if you just want to cook the same recipes with the Wemos as you would do with Arduinos. Some of the ESP8266 have different functions which makes it difficult to use UNO shields on the Wemos D1. Wemos tried to position them as an Arduino UNO competition but discontinued the Website and the manufacturing of the boards after a while. They are still on the market from third party vendors and incredibly cheap. They offer a lot of processing power and memory. This project is about building a small computer based on one of these boards - mostly as a BASIC programmable IoT hub.

The second ingredient to the recipe is a data logger shield. These shield where designed and manufactured for UNOs and contain a very cheap DS1307 real time clock, a SD card holder and a small prototype area. Many Chinese manufactures make them now following the original design.

Typical prices for the two components together would be 12 Euros. 

Now, if you simply plug the shield to to board and try to get it running, you will be disappointed. It will not even boot with the simplest hello world program. The reason for this is that the designers of the data logging shield interpreted Arduino specs very narrowly and the designers of the Wemos board interpreted them very generously. 

All this can be overcome with a bit of shield modding. This makes the project a little more advanced. This tutorial is about the inner workings of some of these components and technologies used.

## What to do?

### Prepare the prototype shield

The prototype shield has two properties that prevent it from working on an Wemos D1. Both can be fixed by modding the board. This can be done step by step by using breadboard wires but eventually we will solder everything together. 

The shield correctly assumes that the SPI bus of the controllers is on pins 10, 11, 12, and 13. This is standard on Arduino UNO with pin 10 being the slave select pin SS. To avoid SPI slaves from activating during boot, the shield pulls pin 10 on high with a small resistor. This is not uncommon and good practice when using SPI peripherals. 

The designers of the Wemos board have attached one digital output of the ESP12 they use to this pin, named it D10 and even labeled it SS on the board. So fine, so good. Unfortunately they have used the GPIO15 pin of the ESP12 for this. Now, ESP8266 board don't boot if this pin is pulled to high during boot. This means that practically no shield which uses SPI and correctly pulls SS to high will run on the Wemos D1 board. 









Solder the PS2 keyboard socket on the outer side of the prototype shield. Then connect the wires. My layout is to use pin 2 of the Arduino for the PS2 clock and pin 3 for the PS2 data line. Pinouts and instruction can be found following this link https://www.pjrc.com/teensy/td_libs_PS2Keyboard.html. My very messy experimental prototype looks like this

![Messy](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4296.png)

Please make sure that you get the pinout right. PS2 keyboard can be fried easily with the wrong polarity. Download the PS2 library. 

Paul Stoffregen's PS2 library is supplied through the Arduino IDE for download. The latest version is 2.4. **This library has a bug in handling keymaps with altgr key like German.** I fixed the bug in my fork if the library https://github.com/slviajero/PS2Keyboard. Paul has included the fix also in his source but the code from the Arduino IDE still may be the old one.

### Mount and connect the LCD display

Stefan's BASIC supports I2C and directly attached 20*4 LCD displays. For my first prototype I used a raw display with a parallel interface which leads to a lot of cables and breadboards. I2C is the better option.

Connect the I2C and voltage wires to the Arduino. I used a small breadboard because I want to use the I2C interface not only for the display but also for the other sensors. 

![I2C Display](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4305.png)

The upper two connectors are ground and 5V. This goes to the prototyping shield and the respective sockets. SDA and SCL are connected to PINs 20 and 21 of the Arduino MEGA.

### Put everything together and upload the software.

## What's next?

## More stuff to come 

I integrated RF2401 radio and I am working on Ethernet for this system to make it a small base station for IoT. 

## Libraries used 

* https://github.com/PaulStoffregen/PS2Keyboard
* https://github.com/Naguissa/uRTCLib
* https://github.com/Naguissa/uEEPROMLib
* https://nrf24.github.io/RF24/
