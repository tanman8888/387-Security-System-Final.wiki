My code for the transmitting end can be found at: https://github.com/tanman8888/387-Security-System-Final/blob/master/myProject/finalCode/transmittingEnd

My code for the receiving end can be found at: https://github.com/tanman8888/387-Security-System-Final/blob/master/myProject/finalCode/recievingEnd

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

**State Machine:**

I've provided detailed notes for my state machine to make it easier to read for you. Below is how the system moves through each state:

```
    int beingTouched[]={2};  //signal that sends to warn that someone is starting the touch password
  int beingKnocked[]={3}; //signal that sends to warn that someone is knocking
  int beingOpened[]={4}; //signal that sends to warn that someone is opening the door with permission
  int beingRobbed[]={5}; //signal that sends to warn that someone is breaking in
  int resetSystem[]={6};  //signal that sends when the system has been reset
   STATE=NS;
 switch(STATE){
  case wait:
    if(openDoor==1){    //if the tilt sensor is tripped
    NS=BREAKIN;         //there is a break in or strong knock(cop or landlord)
    openDoor=0;         //reset tilt sensor value to allow the interupt to be used again
    }
    else if (cap.touched()==16){  //touch value to reset the system
      touchCounter=0;             //this is needed to ensure that the touch password isn't read correct when it isnt
      NS=resetState;              // go to the reset state
    
    }
    else if(cap.touched()>=1)   //if there is a touch, then start reading the touch password
    NS=touchPass;               //this is the state that checks the touch password
    else if (analogRead(knockSensor)>=1)    //if there is a knock then check the knock password
    NS=knockPass;                            //the state that checks the knock password
    else
    NS=wait;        //System just waits if there is no inputs
    break;
  case touchPass:
    if(openDoor==1){    //if the tilt sensor is tripped
    NS=BREAKIN;         //there is a break in or strong knock (cop or landlord)
    openDoor==0;        //reset tilt sensor value to allow the interupt to be used again
    }
    else if(pass==1){   //if either the touch or knock password was entered correctly
    NS=in;              //then you get inside successfully
    pass=0;             //this resets the value received from both the touch and knock password, which ensure that you don't get stuck in the in state
    }
    else if(cap.touched()==16){   //touch value to reset the system
            pass=0;               //I was getting weird bugs without this
      touchCounter=0;             //this is needed to ensure that the touch password isn't read correct when it isnt
      NS=resetState;               // go to the reset state

    }
    else if (analogRead(knockSensor))   //if there is a knock then check the knock password
    NS=knockPass;                     //the state that checks the knock password
    else{
    NS=wait;      //if no input then the system just waits
    pass=0;        //weird bugs without this
    }
    break;
  case knockPass:
     if(openDoor==1){   //if the tilt sensor is tripped
    NS=BREAKIN;         //there is a break in or strong knock (cop or landlor
    openDoor=0;         //reset tilt sensor value to allow the interupt to be used again
     }
    else if(cap.touched()>=1)    //if either the touch or knock password was entered correctly
    NS=touchPass;   // go to the reset state
    else if (knockResponse.equals("OPENDOOR"))    //if the touch password was entered correctly
    NS=in;    //then you get in successfully
    else if (cap.touched()==16){    //touch value to reset the system
    NS=resetState;    // go to the reset state
    pass=0;   //I was getting weird bugs without this
    touchCounter=0;   //this is needed to ensure that the touch password isn't read correct when it isnt
    }
    else
    NS=wait;      // if no input then the system waits
    break;
  case BREAKIN: 
    if(touchReading==16){       //touch value to reset the system
      NS=resetState;      // go to the reset state
      touchCounter=0;
      pass=0;     //I was getting weird bugs without this
      openDoor=0;   //This was only needed in this state for some reaons, without it, then the system will think that there is a break in
    }
    else
    NS=BREAKIN;   //stay in the break in state
    break;
  case in:
  touchReading=cap.touched();
    if(touchReading==16){   //touch value to reset the system
      NS=wait;              // if no input then the system waits
      pass=0;     //I was getting weird bugs without this
      touchCounter=0;       //this is needed to ensure that the touch password isn't read correct when it isnt
    }
    else
    NS=in;      //Stay in the in state until the system is activated again
    break;
   case resetState:
    touchCounter=0;   //reset coount value
    
    NS=wait;
    break;
 }
````

This wouldn't mean anything if you didn't know what happens in each state. All of the methods have been explained earlier in the wiki. I've provided details as to what is going on in each state in the code below:

```
 switch(STATE){
 case wait:
  Serial.println("wait");
  break;
 case touchPass:
  Serial.println("touch");
  pass=touchCheck();    //check the touch password
  vw_send((uint8_t*)beingTouched, 1); //sending data through RF transimission (virtualwire function)
  vw_wait_tx(); //waits until the message is sent (virtualwire function)
  Serial.println("Sent"); //print "Sent" when the message has been sent
  blink();    //blink to determine when the info is sent
  delay(500);
  break;
 case knockPass:
    knockResponse=knockCheck();
    vw_send((uint8_t*)beingKnocked, 1); //sending data through RF transimission (virtualwire function)
    vw_wait_tx(); //waits until the message is sent (virtualwire function)
    Serial.println("Sent"); //print "Sent" when the message has been sent
    blink();    //blink to notify that something was sent
    delay(500);
    break;
 case BREAKIN:
  touchReading=cap.touched();
  if(touchReading==16){
  vw_send((uint8_t*)resetSystem, 1); //sending data through RF transimission (virtualwire function)
  vw_wait_tx(); //waits until the message is sent (virtualwire function)
  Serial.println("Sent"); //print "Sent" when the message has been sent
  blink();    // blink to notify that there is a message sent
  }
  else{
  Serial.println("Get this guy");
  vw_send((uint8_t*)beingRobbed, 1); //sending data through RF transimission (virtualwire function)
  vw_wait_tx(); //waits until the message is sent (virtualwire function)
  Serial.println("Sent"); //print "Sent" when the message has been sent
  blink();       // blink to notify that there is a message sent
  }
  delay(500);
  break;
 case in:
  Serial.println("INNNN");
  vw_send((uint8_t*)beingOpened, 1); //sending data through RF transimission (virtualwire function)
  vw_wait_tx(); //waits until the message is sent (virtualwire function)
  Serial.println("Sent"); //print "Sent" when the message has been sent
  blink();       // blink to notify that there is a message sent
  delay(500);
  break;
 case resetState:
    vw_send((uint8_t*)resetSystem, 1); //sending data through RF transimission (virtualwire function)
  vw_wait_tx(); //waits until the message is sent (virtualwire function)
  Serial.println("Sent"); //print "Sent" when the message has been sent
  blink();     // blink to notify that there is a message sent
  delay(500);
 }
````

To make things easier to understand, I've provided a simple state diagram for my stystem:

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/simple%20state%20diagram.PNG)

### **Upstairs:**

The device at the top of the stairs is meant to get the attention of the owner that there is someone at the door. It will indicate whether someone is knocking or trying to use the touch pass code through the LCD and a little piezo speaker. The speaker buzzes different tones for different entries from the door, that is knocks and touches. This is achieved through the simple tone(speaker,frequency,duration) function that is standard in the Arduino library. An example of this for a knock entry is shown below:

```
tone(buzzerPin,200,700);
````

**LCD:**

An LCD was used to notify the user of what is going on at the door. The library for the LCD that I used comes standard with the Arduino IDE and it's very easy to work with once you know what's going on. The code below is includes the library and declares the pins that will be used:

```
#include <LiquidCrystal.h>

LiquidCrystal lcd(12,11,10,9,6,5);    //Declares the pins that the LCD will use
````

In the setup loop, you need to state the pins that will be writing to the LCD and you will also want to clear the LCD. If you want to write over something, then you have to clear the screen entirely. You can always move to the second row if you want to with the cursor(row,column) function, but to write over something, you have to clear it. This is demonstrated below:

```
  lcd.begin(16, 2);     //initializeds the LCD
   
   lcd.clear();   //You have to clear the LCD screan if you want to write over something
   lcd.write("Noone's at"); //Write to the LCD
   lcd.setCursor(0,1);    //It can only hold 16 characters long, so move to the second line
   lcd.write("the door");   //Finish message
````

The LCD can then be used very easily wherever you want it. Remember that the LCD that I used can only have 16 characters across and 2 rows down. You can move through this with the cursor function explained above. An examole of how I used the LCD is shown below:

```
        lcd.clear();  //You have to clear the LCD screan if you want to write over something
        blink();      //Blink to indicate that data was received
        lcd.print("Someone's trying");   //Write to the LCD that someones touching the door
        lcd.setCursor(0,1);             //It can only hold 16 characters long, so move to the second line
        lcd.print("the touch entry");   //Finish the message
````

**Receiving:**

I've explained how RF works in the beginning of this page, but I though it would be helpful for you to see how the receiving end using the incoming data for useful to see it in action. I've provided comments to help you read through it:

```
  if (vw_get_message(message, &messageLength)) //the function "vw_get_message()" verifies a message has been recieved
                                               // and stores the message in a variable (from virtualwire library)
  { 
    for (int i = 0; i < messageLength; i++)//printing data recieved from RF transission
    {
      Serial.print(message[i]); //print the message
      Serial.print(" ");
      
      if(message[i] == 2) {   //Someone is trying the touch pass code
        touchLCD();           //Call my method for touch entry, which writes to the LCD and buzzes the piezo
      }
      if(message[i] == 3) {   //Someone is knocking
        knockLCD();           //Call my method for knock entry, which writes to the LCD and buzzes the piezo
      }
        if(message[i] == 4) { //If someone successfully opens the door
        blink();              //blink to indicate that it received a message. I had this in the methods for the other messages
        openLCD();            //Call my method for successful entry, which writes to the LCD and buzzes the piezo
      }
      if(message[i] == 5) {   //If there is a break in!!
        breakInLCD();         //Call my method for break in, which writes to the LCD and buzzes the piezo!
      }
          if(message[i] == 6) {   //If the system is reset      
          noTone(buzzerPin);      //Stop any buzzing that may still be going off. That is if the duration isn't through, but the system gets reset
          lcd.clear();            //You have to clear the LCD screan if you want to write over something
          lcd.print("All good");  //Print to the LCD that it's all good now
      }
    }
    Serial.println("Found"); //"Found" prints if a message was recieved
  }
  Serial.println("Loop\n"); //"Loop" prints after a cycle of void loop() is completed
  delay(500);   //This is needed to stay in sync with the receiving end
````
