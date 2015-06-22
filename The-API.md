# Overview
With the Arduino Ethernet Controller the user is able to control a microcontroler over a simple HTTP request. It’s possible to send commands over Notification-Center and the app itself.

To make programming as easy as possible, we decided to write a Library for the Arduino Programming environment.
The library has to be copied in your Arduino library directory.

A example sketch is located in the AEC library folder under examples. It contains all methods and shows you how they are used.
The sketch is well commented and easy to understand.

# Available methods

**setup methods**
* _start( int ip[] , byte mac[], String deviceName)_
* _createButton(String name, char command )_
* _createPinButton(String name, int pin)_
* _createSlider(String name, char command, int startValue, int endValue)_
* _createPinSlider(String name, int pin)_
* _createFeedback(char flag)_
* _createColor(String name, char command)_

**loop methods**
* _searchForClient()_
* _searchForAction(char command, int value)_
* _searchForColor(char command, int valueR, int value G, int valueB, int alpha)_
* _receiveTrigger()_
* _setHTMLrequest(String website)_
* _Feedback(char flag, String message)_

# Setup methods

`start( int ip[] , byte mac[], String deviceName)`
* Initialize the AEC library with IP- , MAC- address and device name. If the IP-address or name was changed by the app, the MCU will load the changed values after restart from the EEPROM. So if you want to start with your default values, you have to set the EEPROM at address 4 to 0 by an extra sketch. `EEPROM.write(4, 0);`  
To get the library initialized, you have to include the Ethernet.h, SPI.h and EEPROM.h library.

`createButton(String name, char command )`  
`createSlider(String name, char command, int startValue, int endValue)`  
`createFeedback(char flag)`  
`createColor(String name, char command)`  

* This Methods have to be called only once for each command. They only work with an Atmega2560 due to the bigger memory of the MCU. Calling this methods set up the commands, which can be imported in the app. You don’t need to add virtual comands manually any more.

`createPinButton(String name, int pin)`   
`createPinSlider(String name, int pin)` 

* These methods are similar to the `createButton()` and `createSlider()` methods. The difference is that they refer to a Pin and are not virtual. 

# Loop methods

`searchForClient()`  

* It’s a neccessary loop method which looks for new clients and catches the incoming HTML request. This method is required for the `searchForAction()` and `searchForColor()` methods. 

`searchForAction(char command, int value)`  

* Filter the HTML request. This is a void method which changes pre-initialized variables!  
Look at the example sketch for more details.

`searchForColor(char comand, int valueR, int value G, int valueB, int alpha)`  

*  It’s similar to `searchForAction()`

`receiveTrigger()`

* This boolean method returns true if a new command is received.  
Be aware that a refresh of the HTML website could cause a trigger.

`setHTMLrequest(String website)`

*  If you set a response webpage via this method, the default webpage will be disabled.

`Feedback(char flag, String message)`

* Send a feedback back to the app with this method. If the flag of this method matches with a feedback-flag in your app, the message will be displayed in there.