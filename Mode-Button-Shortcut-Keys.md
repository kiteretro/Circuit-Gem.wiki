Additional functionality is enabled by sliding the main power switch to the "OFF" position. This will bring up a menu with each key and corresponding action.

By pressing the corresponding button, the action is enabled/executed. 

## Power Switch "OFF" Menu
[[IMAGES/HUD_MENU.png]]

* UP/DOWN - Volume up and down
* RIGHT - Change the way in which the SLEEP and MODE buttons are registered as. When enabled, pressing either of those two buttons will register as a different key press. This helps by allowing those two keys to become action buttons at any time
* A - On screen keyboard on/off toggle (once 'on', move the switch back to the "ON" position and the keyboard will be shown)
* B - Wifi on/off toggle
* SLEEP - Perform a safe shutdown. When pressed, the correct shutdown is issued and within 5 seconds the Pi will power off. Leave the main switch in the "OFF" position
* MODE - Emergency power off. This button combo is enabled _EVEN IF THE PI HAS FROZEN/CRASHED_. At ANY TIME when the power switch is in the "OFF" position and the "MODE" button is pressed, it will disconnect the power to the Pi causing everything to turn off (this is the same as pulling the battery out, but far less invasive)

### Additional Information
* Battery icon - Voltage level of battery
* Thermometer icon - Temperature of the main CPU

## On Screen Keyboard
The keyboard allows simple input by sending key presses. Use the DPAD to move the cursor and A to send. No other keys have been implemented. Disable the keyboard by sliding the main power switch "OFF" and toggling the keyboard (see above).

[[IMAGES/HUD_OSK.png]]