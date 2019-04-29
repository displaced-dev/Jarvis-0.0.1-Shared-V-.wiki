# Flashing Code
Go to [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) and install the Arduino IDE. Then, take the code that we have and flash that to the Arduino. 

# Soldering Pins
Solder the NeoPixel ring to the Arduino. Solder Ground to Ground, Power to 5V and Data Input to Pin 6 on the Arduino. 

# Serial Cable
Take a usb cable that is included with most Arduinos and hook up the arduino and the pi over USB. You now can control the ring simply by asking Jarvis to change the color to an RGB Value. 

# Changing Code
Change `usingArduino = False` to `usingArduino = True` in JARVIS.py

<br>

Example:
<br>
"Hey Jarvis, change color to 0,255,0" (Green)