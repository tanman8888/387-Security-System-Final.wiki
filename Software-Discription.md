### **RF Links:**

The transmitter and receiver is able to send character arrays one way. As I've explained earlier, you need to have to virtual wire library to use RF. This library is included with:

`#include <VirtualWire.h> //for RF communication`

The transmitter is then connected to pin 7, which needs to be declared as shown below:

`int transPin = 7;`

The transmitter then needs to be set up in the setup loop, as shown below:

```  //RF Transmitter setup, from virtualwire library
  vw_set_ptt_inverted(true);
  vw_setup(2000);
  vw_set_tx_pin(transPin);
  analogReference(DEFAULT);
````

You then declare variables that are used to hold the value that you want to send. This variables hold specific locations in the array that is being sent. This is how the receiving end knows what the incoming signals actually correspond to. I will explain this later in the door section. Values can then be sent from the transmitter to the receiver as shown below:

``` vw_send((uint8_t*)VARIABLETHATYOUSET, 1); //sending data through RF transmission, sends a 1 for that array location
    vw_wait_tx(); //waits until the message is sent (virtualwire function)
    Serial.println("Sent"); //print "Sent" when the message has been sent
    volumeUp = false; //reset the volumeUp boolean for the next loop
    delay(500);    //This delay is required to keep sync with the receiver
````

For the receiving end, we have to declare an array that will hold the incoming values as shown below:

```//Iniitializes message which will store data recieved from trasmitter
byte message[VW_MAX_MESSAGE_LEN];
//messageLength is to assist in recieving data
byte messageLength = VW_MAX_MESSAGE_LEN;
````

Just like the transmitting end, you need to declare which pin will read the incoming data, for me I used pin 7. This is shown below:

```
const int recPin = 7; //data line from RF reciever
````

The receiver is then setup in the setup loop as shown below:

```  //RF Reciever setup, from virtualwire library
  vw_set_ptt_inverted(true);
  vw_setup(2000);
  vw_set_rx_pin(recPin);
  vw_rx_start();
````

The receiver can then read incoming signals with the pattern below. The function "vw_get_message()" verifies a message has been received  and stores the message in a variable (from virtualwire library).

  if(vw_get_message(message, &messageLength))    
                                       
  {
```                                           
  for (int i = 0; i < messageLength; i++)//printing data recieved from RF transission
    {
      Serial.print(message[i]); //print the message
      Serial.print(" ");
      
      if(message[i] == 2) {
        touchLCD();
      }
````

Essentially all that it is doing is checking to see if there is an incoming signal and then if it matches a certain value that corresponds to the previously determined variables, then it does the corresponding reaction. This type of communication system is very simple, but it allowed for easy integration into my project.

### **Door:**

**Capacative Touch Sensor:**

The library for this sensor needs to be included at the top of your code. I've included the some pin declarations that I didn't wire, simply because it wouldn't work correctly with the RF communication. I've also included the declarations for the other modes that the sensor has:

```
#include <Wire.h>
#include <SPI.h>
#include <Adafruit_CAP1188.h>

// Reset Pin is used for I2C or SPI
#define CAP1188_RESET  9

// CS pin is used for software or hardware SPI
#define CAP1188_CS  10

// These are defined for software SPI, for hardware SPI, check your 
// board's SPI pins in the Arduino documentation
#define CAP1188_MOSI  11
#define CAP1188_MISO  12
#define CAP1188_CLK  13

// For I2C, connect SDA to your Arduino's SDA pin, SCL to SCL pin
// On UNO/Duemilanove/etc, SDA == Analog 4, SCL == Analog 5
// On Leonardo/Micro, SDA == Digital 2, SCL == Digital 3
// On Mega/ADK/Due, SDA == Digital 20, SCL == Digital 21

// Use I2C, no reset pin!
Adafruit_CAP1188 cap = Adafruit_CAP1188();

// Or...Use I2C, with reset pin
//Adafruit_CAP1188 cap = Adafruit_CAP1188(CAP1188_RESET);

// Or... Hardware SPI, CS pin & reset pin 
// Adafruit_CAP1188 cap = Adafruit_CAP1188(CAP1188_CS, CAP1188_RESET);

// Or.. Software SPI: clock, miso, mosi, cs, reset
//Adafruit_CAP1188 cap = Adafruit_CAP1188(CAP1188_CLK, CAP1188_MISO, CAP1188_MOSI, CAP1188_CS, CAP1188_RESET);
````
 The following code sets up the array that hold the touch pass code that the guest can enter:

```
const int touchLength2 = 4; //How many touches are in your secret touch
const int secretTouch[touchLength] = {1,8,4,2};
````

The chip then needs to be initialized in the setup loop as shown below and if it isn't found, then the system will get stuck in a loop:

```  
// Initialize the sensor, if using i2c you can pass in the i2c address
  // if (!cap.begin(0x28)) {
  if (!cap.begin()) {
    Serial.println("CAP1188 not found");
    while (1);
  }
  Serial.println("CAP1188 found!");
````

My method for detecting whether or not the touch pass code was entered correctly was quite simple. All that I did was create an array with the desired pass code in the beginning of the code. I would then increment the a variable that holds the number of correct attempts that were mad in a row. In order to check for the correct sequence, I would check the array at the position of the correct attempts. If the guest is able to make enter the correct pass code, then the person will make it to the bottom of the method and return the number 1. If the user enters the wrong input, then the method will return a 0. The code below is a short example of this technique:

```
touchReading=cap.touched();
  //delay(100);
  if (touchReading==touch1) { //if its the right touch value
    if (secretTouch[touchCounter] == touch1) {  //if the touch value is in the correct order 
      //The touch was correct, iterate the counter.
      touchCounter++;
      Serial.print("Correct");Serial.println(touchReading);
    } else { 
      //The touch was incorrect, reset the counter
      touchCounter = 0;
      Serial.println("Fail - You are a spy!");
      return(0);
    }
  }
````

**Knock Checker:**

The piezo element creates a varying voltage, which can be read from one of the analog pins of the Arduino. The logic behind detecting the knock sequence is similar to the touch pass code. The big difference is that I had to set up thresholds that would determine the type of knock that was made. It increments the array that was set up earlier in the code to check if the sequence is correct. A small example of this method is shown below:

```  
if (sensorReading >= thresholdHIGH) {
 
    if (secretKnock[secretCounter] == 1) { //Check to see if a Hard Knock matches the Secret Knock
                                           // in the correct sequence.
      //The Knock was correct, iterate the counter.
      secretCounter++;
      Serial.println("Correct");
 
    } else {
 
      //The Knock was incorrect, reset the counter
      secretCounter = 0;
      Serial.println("Fail - You are a spy!");
    }
````

**Tilt Sensor Interupt:**

I wanted to check when the doorknob was turned without the security codes being entered correctly. I was running into problem of the sensor not being activated when it was in various states. In order to get around this, I set it up as a raising interrupt as shown below:

```
attachInterrupt(0, tilt, RISING); //This creates an interrupt for when the value read at the tilt sensor is high
````

I'm then able to call my tilt method whenever there is a closed connection with the ball completing the circuit.

### **Upstairs:**



**State Diagram:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/simple%20state%20diagram.PNG)
