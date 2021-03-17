# DIY Capacitive Touch Sensing

This page outlines how to create a custom capacitive touch sensor using an Arduino and the CapSense library. The sensor itself can be anything from an apple to a piece of aluminum foil. This piece is known as the electrode. Other components that are needed are an LED, a current-limiting resistor for it, and a large resistor. 
Note: Any "large" resistors used in this project should range from 100 kOhms to 10MOhms. Higher resistance results in a more sensitive sensor. 
Here is a link to a Youtube video of the working circuit: [LINK](https://youtu.be/2esoQbcUesc)

### Schematic

![A Fritzing schematic of a circuit containing a DIY electrode](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/DIY_electrode.jpg)

### Code
The code I used for this project was derived from an example code included in the CapSense library.
Here is a link to the Arduino website where the CapSense library and documentation can be found: [LINK](https://playground.arduino.cc/Main/CapacitiveSensor/)
 
Here is a link to the code I used: [LINK](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/diy_electrode.ino)

Note: The threshold to toggle the LED in my code works for a 10 MOhm resistor. It needs to be adjusted for other resistor values. 