# DIY Capacitive Touch Sensing

This page outlines how to create a custom capacitive touch sensor using an Arduino and the CapSense library. The sensor itself can be anything from an apple to a piece of aluminum foil. This piece is known as the electrode. Other components that are needed are an LED, a current-limiting resistor for it, and a large resistor. 
Note: Any "large" resistors used in this project should range from 100 kOhms to 10MOhms. Higher resistance results in a more sensitive sensor.  
Here is a link to a Youtube video of the working circuit: [VIDEO](https://youtu.be/2esoQbcUesc)  
Here is a link to a Youtube video of 4 electrodes working closely together to control some lights: [VIDEO](https://youtu.be/iPXyQo3x7Zc)

### Schematic

![A Fritzing schematic of a circuit containing a DIY electrode](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/DIY_electrode.jpg)

### Code
The code I used for this project was derived from an example code included in the CapSense library.
Here is a link to the Arduino website where the CapSense library and documentation can be found: [LINK](https://playground.arduino.cc/Main/CapacitiveSensor/)
 
Here is a link to the code I used: [LINK](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/diy_electrode.ino)

Note: The threshold to toggle the LED in my code works for a 10 MOhm resistor. It needs to be adjusted for other resistor values. 

### Benchmarks
Below are some graphs that relate distance above sensor to sensor reading for different resistances. This experiment was conducted on the circuit above with resistances of 100 kilohms, 1 megaohm, and 10 megohms. The experiments were conducted using an upright ruler to measure distance, and an electrode that was made of an 8cm x 8cm piece of aluminum foil glued to a piece of cardboard for rigidity.  
![Graph of 100 kilohm resistor reading vs distance](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/r100k.jpg)  
![Graph of 1 megohm resistor reading vs distance](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/r1m.jpg)  
![Graph of 10 megohm resistor reading vs distance](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/r10m.jpg)  

Here is an example of Arduino's serial plotter featuring two long presses on the electrode and a series of brief presses.  
![Serial plotter graph 1: long presses and short presses](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/Screenshot%20(40).png)  

The next image shows the difference in presses when a 10nf capacitor was added to the system between the electrode and the Arduino's ground.  
![Serial plotter graph 2: capacitor influence](https://github.com/corbitjb/Basic_Chip_Interfacing/blob/main/capacitor_included.JPG)  
One can see that the capacitor raises the value of the reading, and slightly stabilizes the reading. Overall, there is little effect. 