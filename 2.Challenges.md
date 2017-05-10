I was running into problems with having the tilt sensor being tripped when there was a knock at the door. I tried to get around this by making the knock detection an interrupt as well. I was unable to get this working together correctly because the knock would activate the raising interrupt, but it wouldn't access my knock detection method correctly. I was able to get the tilt sensor to work correctly by adding a timer and creating a debounce delay to create a more accurate reading.

```
 if(knobTime-last_knobTime<=6500){
  // If the tilt changed, due to noise or tilting: 
  if (tiltReading != lastTiltState) {
    // reset the debouncing timer
    knobTime,lastDebounceTime = millis();
  } 
````

I then had to mess with the debounce time to make sure that it would work for a door knob being turned. I was able to get  it to work the way I wanted, but there is a slight delay for the system actually recognizing that it was tripped. You can sadly see this in my video demo. If the sensor isn't held upside down long enough, then it won't recognize it at all. I had to do this to avoid the knocking tripping the alarm.

I had originally proposed this project to use bluetooth to communicate back and forth. Unfortunately after about 15 hours of work, I found out that the modules that I was using was unable to act as a central unit. I was working with the Arduino 101, which has built in bluetooth, and the bluefruit le uart friend. I was able to get the to connect and continuously search and connect to each other if they happens to disconnect. I was unable to get the to send useful information back and forth. I was able tot have them read what their UUID was and what characteristics and services it had, but it was unable to actually read the messages. I connected them to my phone and was able to read and write through bluetooth with no problem at all. I later found a forum that stated that what I wanted to do couldn't be achieved because neither of my modules could act as a central unit. The link is provided below:

http://forum.arduino.cc/index.php?topic=370579.0

