## A word on sensors 

There are countless sensors for Arduino systems. Some can be simply accessed with the analog or digital outputs of an Arduino as they generate only simple output messages. Typical examples are humidity sensors, light sensors and PIR sensors. 

![PIR Sensor](https://github.com/slviajero/tinybasic/blob/main/docs/img/IMG_5768.png)

Other sensors need complex serial protocols to access then. There are many libraries around for Arduinos to read these sensors. The quality of these libraries varies. Some are very good but even among the common ones there are a few bad apples. While it would be possible to read sensors directly from BASIC, a generic interface for sensor code has been added. 

The following sensors are supported right now

1. DHT11 and DHT22 environment sensors 
1. SHT3x environment sensors
1. AHT10 environment sensors
1. MQ2 gas sensors
1. LSM6 gyroscopic sensors
1. BMP280 environment sensors
1. BME280 environment sensors

From the list it is clear how I use BASIC mostly: environmental monitoring applications.

## Compile BASIC with the sensor code

Define the macro ARDUINOSENSORS in the hardware definition code. Then look for the sensor definition code section

`#ifdef ARDUINOSENSORS`

`#undef ARDUINODHT`

`#define DHTTYPE DHT22`

`#define DHTPIN 2`

`#undef ARDUINOSHT`

`#undef  ARDUINOMQ2`

`#define MQ2PIN A0`

`#undef ARDUINOLMS6`

`#undef ARDUINOAHT`

`#undef ARDUINOBMP280`

`#undef ARDUINOBME280`

`#endif`

If you need one of the sensors, also set the macro here to define. Make sure that you have the necessary library installed. 






## Libraries 

The libraries used in the code are all standard libraries from the Arduino library manager.

* DHT library: DHT.h
* SHT library: SHT3x.h
* MQ2 library: MQ2.h
* LMS6 library: Arduino_LSM6DSOX.h
* AHT library: Adafruit_AHTX0.h
* BMP280 library: Adafruit_BMP280.h
* BME280 library: Adafruit_BME280.h