![Shield with Wemos](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4426.png)

![Small system](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4428.png)

## What do you need?

* Wemos D1 R1 ESP8266 boards
* USB Cable to connect it to your computer
* a working Arduino IDE on your computer
* a datalogger shield with DS1307 real time clock and SD card reader
* an SD card
* a PS2 connector socket and a PS2 keyboard 

Optionally a I2C LCD display.

## The story

![Wemos plus  datalogger](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4415.png)

This project is about building a small IoT computer running with BASIC with low cost components. There is a lot of powerful hardware on the market that can be used for it. Integrating them properly can get a lot of compute power for almost no money. 

The computer presented here serves in my home as an MQTT display station. It is connected to Wifi, reads messages from an MQTT broker, displays and records them. It has an PS2 keyboard interface and can be used as a standalone system. Alternatively the programs on it can be changes via the serial or USB interface.

I use some really funny, slightly outdated components to build it. The key ingredients to the recipe, the Wemos D1 R1 board and the SD/DS1307 datalogger shield are incompatible without hardware modifications. The fun in this project is to make two things work together that weren't properly designed for it.

The Wemos D1 R1 boards appeared around 2015. They are based on a ESP8266 and look like an Arduino UNO. The pinout is identical to the UNO which can be misleading if you just want to cook the same recipes with the Wemos as you would do with Arduinos. Some of the ESP8266 pins have different functions which makes it difficult to use UNO shields on the Wemos D1. Wemos tried to position them as an Arduino UNO competition and pretended them to be compatible with UNO shield. After a while they discontinued the Website and the manufacturing. The boards are still on the market from third party vendors at 6 Euros a piece. They offer a lot of processing power and memory. 

The second ingredient to the recipe is a data logger shield. These shield where designed and manufactured for UNOs and contain a  DS1307 real time clock, a SD card holder and a small prototype area. Many Chinese manufactures make them now following and  original design from around 2010. They come at 4 Euros a piece.

Typical prices for the two components together would be 10 Euros. 

Now, if you simply plug the shield to to board and try to get it running, you will be disappointed. The ESP8266 cpu will not even boot. The reason for this is that the designers of the data logging shield interpreted Arduino specs very narrowly and the designers of the Wemos board interpreted them very generously. 

All this can be overcome with a bit of shield modding. This makes the project a little more advanced. This tutorial is about the inner workings of some of these components and technologies used.

## What to do?

### Prepare the prototype shield

The prototype shield has two properties that prevent it from working on an Wemos D1. Both can be fixed by modding the board. This could be done with breadboard wires at first but in the end all should be soldered together to build a useful small computer.

### Fixing the SPI pins

The shield correctly assumes that the SPI bus of the controllers is on pins 10, 11, 12, and 13. This is standard on Arduino UNO with pin 10 being the slave select pin SS. To avoid SPI slaves from activating during boot, the shield pulls pin 10 on HIGH with a small resistor. This is not uncommon and good practice when using SPI peripherals. So, the shield does everything right.

The designers of the Wemos board have attached one digital output of the ESP12 to this pin. They named it D10 and even labeled it SS on the board. So fine, so good. 

Unfortunately they have used the GPIO15 pin of the ESP12 for this. Now, ESP8266 board don't boot if this pin is pulled to high during boot. This means that practically no shield using SPI and (correctly) pulling up SS to HIGH will run on the Wemos D1 board. The board designers could have used any other ESP12 GIO for it but that would have made their life just a little more complicated because it would have made the board layout a little bit more complex. They probably did't understand SPI bus details and just copied the Arduino schematics. Big fail.

A simple solution for this is simply to bend the D10 pin upward or remove it altogether.

![Pin mod](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4417.png)

With this modification the microcontroller will boot correctly. We can connect another pin of the Wemos to the shield SS pin later on and get the SD card reader running.

I recommend to use pin D8 for this. Reasons for this are explained later.

### Fixing the I2C interface

There is another little incompatibility that needs to be fixed.

The Wemos board uses the pins in the upper left corner next to the reset button for the two I2C signals SDA and SCL. This is what an Arduino UNO also would have. Older models of the Arduino, like the Diecimila, didn't have these pins. They used the A4 and A5 pins diagonally on the other side of the board. This is the standard definition in the Arduino IDE. On an Arduino UNO the A4 and A5 are connected with the SDA and SCL pins on the other side of the board. 

The Wemos D1 board designers didn't do the. The pins A2-A5 on the bottom right corner of the board are unconnected.  

![Wemos pin flaw](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4415-1.png)

The shield designers assumed that it wouldn't matter and both ports can be used. They only connected to A4 and A5 and don't use the SDA, SCL pins on the upper right corner although they are labeled as SDA and SCL and although there is even a small area for an additional I2C socket in this area. 

This mess can be fixed on the shield adding two wires to connect the right pins.

![SDA mod](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4418.png)

The schematics of the board modifications up to this point would look like this 

![Wemos schematics](https://github.com/slviajero/tinybasic/blob/main/docs/img/shieldmod1_Steckplatine.png)

With these two modifications you can use the shield on the Wemos. There is a real time clock, an SD card and a working I2C bus for all kind of sensors.

### Adding a keyboard socket 

There is a lot of space on the prototype area of the boards. A PS2 socket connected to two of the remaining PINs is useful either for standalone operation of the computer or for general peripherals to be connected to it. 

PS2 needs two pins, one of them for the clock signal and the other for data input. The clock pin has to be interrupt ready. The only free interrupt ready pin of the Wemos with the shield is pin 9. Pin 8 cannot be used for interrupts on the ESP8266. This is the reason why pin 8 is used for the slave select and pin 9 is left free in the shield modding. Pin 2 is available for the data connection of the PS2 socket. Connect the pins to the PS2 connector like this:

![Schematics PS2](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4489.png)

The complete shield looks like this.

![Complete modified shield](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4488.png)

It can now be mounted on the Wemos board. I usually put them on a small piece of plywood and add a breadboard if I use the parts in the lab.

![Complete Wemos computer](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4487.png)

### Upload the software. 

I use my IoT BASIC interpreter on this hardware configuration. If you want to do this, download the software from my repo https://github.com/slviajero/tinybasic/tree/main/TinybasicArduino 

You will need to edit the file hardware.h and set the definition 

#define WEMOSSHIELD 

This will set all necessary hardware parameters for this configuration. If you want to use the PS2 keyboard, please download my patched PS2 library from https://github.com/slviajero/PS2Keyboard. The unmodified Arduino library doesn't work with ESP8266. You will also need uRTCLib with can be downloaded in the Arduino IDE. 

Edit the file wifisettings.h and enter your WLAN settings.

Compile the sketch with the board setting Wemos D1 R1 in the ESP8266 board menu of the Arduino IDE.

After uploading the software you should see the BASIC input prompt

`Stefan's Basic 1.3b Memory 32000 0`

`SDcard ok `

`> `

Entering `netstat` here will show you the Wifi and MQTT server status. The system will answer 

`Wifi connected `

`MQTT state -1`

`MQTT out topic `

`MQTT inp topic `

`MQTT name iotbasicxxx`

if Wifi is connected successfully. 

## What's next?

### Read and write MQTT messages from BASIC

An overview of the BASIC commands and how to use IoT BASIC can be found on my [my wiki](https://github.com/slviajero/tinybasic/wiki/Language-features-of-Stefan's-BASIC-as-compared-to-Dr.-Wang's-Palo-Alto-BASIC,-Apple-1-BASIC,-and-Dartmouth-BASIC). The language is mostly standard BASIC with a few differences like Apple 1 style string handling and IoT helper functions.

This tutorial will focus mainly on the MQTT features of the BASIC interpreter. MQTT is build in as a proof of concept code with unencrypted an unauthenticated communication. The MQTT broker address is compiled into the code:

`const char* mqtt_server = "test.mosquitto.org";`

`const short mqtt_port = 1883;`

This is the mosquitto test server. Any other open MQTT broker can be used.

Writing to an MQTT topic is initiated by first opening the MQTT I/O stream with a topic name.

`OPEN &9, "iotbasic/data" ,1`

&9 is the MQTT I/O stream, the string is the topic name and 1 is the flag to open a stream for writing. The netstat command should now show an output like this

`> netstat`

`Wifi connected `

`MQTT state -1`

`MQTT out topic iotbasic/data`

`MQTT inp topic `

`MQTT name iotbasicxxx`

The output topic is set to the specified value. Sending a message to this topics is done with the PRINT command

`PRINT &9, "hello world"`

The network status should now be 

`Wifi connected `

`MQTT state 0`

`MQTT out topic iotbasic/data`

`MQTT inp topic `

`MQTT name iotbasicWOR`

An MQTT state 0 indicates and active connection. The MQTT name is set randomly to make it unique. If you listen to the topic on a client program you can see the message. I recommend EasyMQTT app from https://www.easymqtt.app for this. 

A stream can be open for reading with the command 

`OPEN &9, "iotbasic/commands", 0`

The flag 0 opens the stream for reading. Sending a message to the topic from an MQTT client like EasyMQTT will cause the message to be buffered for reading in BASIC with a background task. The BASIC function AVAIL(9) checks if there is data to read. If `PRINT AVAIL(9)` delivers a value greater 0 you can input and display the message with

`INPUT &9, A$`

`PRINT A$`

BASIC will keep the read stream open and active with keep alive mechanisms indefinitely. If the connection to the MQTT server fails it is automatically reconnected. If no read topic is specified, the MQTT connection is closed after a while but rebuild after the next PRINT to the channel &9. All the background tasks and ESP8266 specific yield() mechanisms are handled by the BASIC interpreter as well.

### Measuring data and sending them via MQTT

A typical device to connect to a board like this could be a soil humidity sensor. Every Arduino hobbyist has one laying around somewhere. Alternatively, an analog light sensor could also be used. 

![Humidity sensor](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4491.png)

Connect the sensor to the power and the analog input A0. In BASIC, analog data is read with the AREAD() function. Check the sensor by typing 

`PRINT AREAD(AZERO)` 

The output should be a value between 0 and 1023 according to the conventions of Arduino analog data. 

A small BASIC program to measure the soil humidity periodically and transfer the data to the MQTT broker could look like this: 

`10 OPEN &9,"iotbasic/data",1`

`20 H=AREAD(AZERO)`

`30 PRINT &9,H`

`40 DELAY 1000`

`50 GOTO 20` 

After typing this into the console, save the program with `SAVE "hum.bas"`to the SD card. Then start the program with RUN. You should see MQTT messages coming in in your EasyMQTT app every second. The program can be interrupted by sending the # character via the serial console and you return to the command prompt.

If a program is saved with the name autoexec.bas, it will be started automatically after reboot of the system. This way you can disconnect the microcontroller from the computer, connect it to a power supply or battery and start to run it as a standalone sensor system. Like in interactive mode, sending # from the console will stop the program and give you access to the command prompt.

### Activate the real time clock

The real time clock has to be set once to run. Setting the time is done using the special array @t(). Setting the clock to Sunday, March, 6th 2022, 14:10:00 can be done by entering 

@t(0)=0 : @t(1)=10 : @t(2)=14 : @t(3)=6 : @t(4)=3 : @t(5)=22 : @t(6)=0

after the BASIC command prompt. The elements of the time can either be displayed individually or together using the special string @t$.

`PRINT @T$`

will show

`14:10:02-6/3/22`

### Saving data to the SD card

Modify the program above by typing in a few more lines

`50 OPEN &16,"hum.dat",2`

`60 PRINT &16,@T$,H`

`70 CLOSE &16,2`

`80 GOTO 20`

Save the program, then run it. You should see data in the MQTT channel. After a while, disconnect the microcontroller from the computer, remove the SD card and look at the file hum.dat on it. It will contain the data line by line with timestamp and measured value. The OPEN statement opens the file channel &16 with the filename "hum.dat" with the flag 2 which means append. The file is closed after every write to make sure it is flushed correctly to the disk. The SD card can be removed and reinserted 

### Adding a display 

For this extension you will need a 20x4 LCD display with an I2C interface. Smaller display also work but the display dimension have to be changed in the BASIC code. 

![LCD display](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4492.png)

Power the system down, then connect the display to the 5V and GND power pins and to the SCL and SDA pins of the microcontroller. Restart the system.

`PRINT &2, "hello world"` 

should show the text on the screen. 

`PUT &2, 12`

clears the screen. 12 is the ASCII value for form feed. &2 is the display output stream. The display can scroll and has a subset of the VT52 control characters for cursor control. 

### Receive and display MQTT messages

Type in `NEW` to clear the program storage, then enter a small MQTT reader program.

`10 OPEN &9,"iotbasic/commands",0`

`20 IF AVAIL(9)=0:DELAY 1000:GOTO 20`

`30 INPUT &9,A$`

`40 PUT &2,12`

`50 PRINT &2,@T$`

`60 PRINT &2,A$`

`70 GOTO 20`

Save the program by typing in `SAVE "display.bas"` and run it with `RUN`.

When the program is running, send MQTT message to the topic iotbasic/commands and see them displayed on the LCD screen with the respective time stamp.

![MQTT data display](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_4494.png)

### Connect a keyboard

Keyboards and standalone mode is described in detail in another recipe. Read here for more: https://github.com/slviajero/tinybasic/wiki/Projects:-3.-Rockwell-AIM-65-lookalike-computer

### Evil electronics

Some of you may have noticed the evil part in some of the things we are doing. The ESP8266 is a 3.3V machine. The chip is not specified for 5V operations. Yet we connect a PS2 keyboard and a LCD display to it. Both need 5V and will put that higher voltage on the input pins of the Wemos D1 R1. The shield we are using is also a 5V shield. Actually, our peripherals should fry the chip. 

I have written a few mild words of criticism about the Wemos D1 R1 board design. The designers tried to create a UNO compatible board in a quick and dirty way. The thing they did right is voltage tolerance. There was a lot of discussion if the board is 5V tolerant when it appeared on the market. Officially and by specification it never was. In practice it is. I have tried all kinds of 5V components on its I2C bus and they all work fine. This is why I like the board so much despite its design flaws. It is not a beginner board but it has a lot of potential.

### Why BASIC?

Why on Earth use BASIC, the most outdated of the outdated programming languages to do IoT? Lua and Python are much better for it. C++ is the implementation language of most microcontroller software. And why a BASIC dialect which is based on language concepts from 1977 instead the newer one?

First of all, because it is fun to create a programming language from scratch. 

Secondly, I observed that most of my IoT programs have a very simple logic. They are of the type "Read a sensor and broadcast the value every 10 seconds." What makes them complex is the hardware integration, sensor code, I2C and SPI protocols and MQTT connection stuff. All this complexity is encapsulated in the BASIC interpreter code which currently is approximately 200 kB. this helps to focus on the simple things.

Thirdly, the BASIC interpreter scales from very small Arduino UNO systems up to ESP32 and Raspberry PI. It is the some language with the same features. The small BASIC programs are fully portable between these different systems. I still compile the interpreter in its smallest version for a AVR 168 CPU to make sure that it stays compact. 

## More stuff to come 

The Wifi and MQTT code is only a proof of concept. Encrypted and authenticated MQTT is needed. LoraWAN is in preparation. For Lora I worked with the Heltech Lora system which have many interesting features. 

## Libraries used 

* https://github.com/slviajero/PS2Keyboard
* https://github.com/Naguissa/uRTCLib

## Board links

* http://arduino.esp8266.com/stable/package_esp8266com_index.json

## Last word

This recipe has been published at instructables.com as https://www.instructables.com/The-10-Euro-IoT-Computer-With-ESP-8266/




