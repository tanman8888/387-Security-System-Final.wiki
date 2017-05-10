### **Transmitting End (at the door)**

**Arduino Uno:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/arduino%20uno.PNG)

I used two Arduino Unos to operate this system simply because they are the cheaper Arduinos and they have enough memory to integrate everything nicely. Other microcontrollers can be used, but my code may need to be altered slightly.

**Piezo Element:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/piezo.PNG)

The piezo element was used to detect if there was a knock and the intensity of the knock. The piezo will create voltages when attached to ground on both ends while it is being vibrated. I was able to read this voltage with an analog pin on the Arduino. With this data, I was able to create a unique knocking pattern that could disable the alarm and allow the guest to enter. 

More info can be found at: https://www.adafruit.com/product/1739

**Capacitive Touch Sensor:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/cap.PNG)

This is the sensor that was used to detect touch. The sensor reads various 8-bit values corresponding to different pins. So pin one has a value of 1, pin two has a value of 2, pin three has a value of 4 and the pattern continues for the 8 pins. I was able to read these value and correspond them to a specific location, which allowed me to create a passcode from touches. My idea for this was to connect it to metal parts of the door like the knob, hinge (if it is visible from the outside), mailbox, and the plates that hold the windows. A video of this idea is linked below:

https://www.youtube.com/watch?v=iruxVBYgoxQ

The following link provides help if you want to use the other modes: https://learn.adafruit.com/adafruit-cap1188-breakout/downloads

The data sheet can be found at: https://github.com/tanman8888/387-Security-System-Final/blob/master/dataSheets/CAP1188.pdf

**Tilt Sensor:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/tilt%20sensor.PNG)

This is a simple switch that is activated by either closing or opening the connection that is made with the little ball inside the sensor. I wanted something to detect when a door is opened. There were many options to choose from, but I thought that a simple and cheap solution to this would be a tilt sensor. Attaching one of these to a doorknob can read when the knob is turned. So for my project, I wanted it to trigger an interrupt with it was set to high while either the touch or knock pass codes weren't entered correctly.

The data sheet can be found at: https://github.com/tanman8888/387-Security-System-Final/blob/master/dataSheets/Ball-Rolling%20Switch%20AT.pdf

**433Mhz Rf Transmitter and Receiver Link Kit:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/rf.PNG)

This kit consisted of one transmitter and one receiver. I needed something that would transmit data from one end of the steps to the other, so this was a good option. Overall, they were very easy to work with, but I ran into issues with using this and the capacative touch sensor at the same time. I was able to get around this by using a different mode on the capacative touch sensor. You will need to download the virtual wire zip that I have included in the example codes folder that is within the myProject file. You will then need to unzip this file into your library folder of your Arduino IDE.

More info can be found at: https://www.amazon.com/SMAKN%C2%AE-433Mhz-Transmitter-Receiver-Arduino/dp/B00M2CUALS

**LCD:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/LCD.PNG)

I used an LCD screen to display what is going on at the door to the owner that's at the top of the steps. The LCD consists of two different lights that light across the screen and beneath it. When you write characters to the screen, the crystals turn into a liquid and for the shape that you write. The liquid is then cooled and forms a crystal. This is then displayed when the light coming across the screen hits it.

The data sheet can be found at: https://github.com/tanman8888/387-Security-System-Final/blob/master/dataSheets/LCD%20dataSheet.pdf

**Peizo Speaker:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/piezo%20speaker.PNG)

This is exactly the same as the peizo element discussed above. The only difference between the two is the casing. I used this one to buzz when there is input from the door.

The data sheet can be found at: https://github.com/tanman8888/387-Security-System-Final/blob/master/dataSheets/piezoSpeakerDataSheet.pdf

### **Transmitting End Circuit:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/transmitting_bb.jpg)

### **Receiving End Circuit:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/receivingEndCircuit_bb.jpg)




