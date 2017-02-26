# MAC Address

The [Ethernet shield](https://www.arduino.cc/en/Guide/ArduinoEthernetShield) needs a MAC address, assigned via software, to get on the network. Some shields come with stickers that have MAC addresses; mine didn't. I tweaked the MAC address as seen in the examples so it was different.

# Pin Conflict with LCD Shield

The Ethernet shield I got uses pins 10-13 based on the [V1 specs](https://www.arduino.cc/en/Main/ArduinoEthernetShieldV1). The LCD shield I have uses pin 10 as the backlight enable/disable pin. ☹️ To fix this conflict I wired pin 3 of the Arduino to pin 10 of the LCD shield. I use the backlight enable/disable to "turn on/off" the display. Some folks just clip pin 10 off the LCD shield; I didn't go that route.
