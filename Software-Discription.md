**RF Links:**

As I've explained earlier, you need to have to virtual wire library to use RF. This library is included with:

`#include <VirtualWire.h> //for RF communication`

The transmitter is then connected to pin 7, which needs to be declared as shown below:

`int transPin = 7;`

The transmitter then needs to be set up, as shown below:

```  //RF Transmitter setup, from virtualwire library
  vw_set_ptt_inverted(true);
  vw_setup(2000);
  vw_set_tx_pin(transPin);
  analogReference(DEFAULT);
````

You then declare variables that are used to hold the value that you want to send
