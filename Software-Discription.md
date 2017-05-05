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

```const int recPin = 7; //data line from RF reciever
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


**State Diagram:**

![](https://github.com/tanman8888/387-Security-System-Final/blob/master/Media/simple%20state%20diagram.PNG)
