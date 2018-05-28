
# Description of the project

Describe your project here ...

# Team Members

* Nilsu Pamuk
* Anıl Yıldırım
* Berkay Taçyıldız 

# Repository Structure 

### Hardware setup
 We used an Arduino Uno, a breadboard, a HC-SR04 ultrasonic sensor and an ESP8266 wifi module
Connections:
* RXD of wifi module to RXD of Arduino-uno
* TXD of wifi module to TXD of Arduino-uno
* VCC and CH_PD of wifi module to 3V3 of Arduino-uno
* GPIO0 and GND of wifi module to GND of Arduino-uno

* VCC of ultrasounic sensor to 5V of Arduino-uno
* Trig of ultrasounic sensor to digital 9 of Arduino-uno
* Echo of ultrasounic sensor to digital 8 of Arduino-uno
* GND of ultrasounic sensor to GNd of Arduino-uno

### Flow of data 
Draw flow of data in your **implementation**. At each node, specify the name of the code that processes the input data and produces the output. Note that the code name, input data name, output name must be consistent with the names at the Code part.

### Development Environment
In this part, describe your development environment. Mainly,
* Development Operating System such as ubuntu 16.04.1
* Development tools(nodeJs, react, node-RED etc., mongoDB) with exact version such as node-RED v0.17
* System Configurations for each file existing in Repository
