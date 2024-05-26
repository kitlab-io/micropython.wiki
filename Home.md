## 1. What is JEM?
- Pocket STEM IoT device that runs MicroPython
- Allows students and STEM enthusiasts to create their own STEM toys or experiments
- Users can create there own "kits" and user interface that runs on our KitLab mobile app or web app
- Users can share their kits with others to edit or use
- Teachers can get their students up and running in less than 60 seconds with only a phone
- Cables and Computers are optional!

![enclosure-rotate](https://github.com/kitlab-io/micropython/assets/11626839/d51bf8fa-0f9d-4585-b5df-882a6195497e)

![ecosystem](https://docs.google.com/drawings/d/e/2PACX-1vTJWYBf_EjewxG4mr6oYMkv_l4EAJHhQUFD7Jm3hxTgOXxt77tHGLz-2n6ojCapAXhnIb4CiIjUqN79/pub?w=960&h=720)

## 2. Quickstart
1. Turn on JEM with power switch

![jem-short-480](https://github.com/kitlab-io/micropython/assets/11626839/a77fde03-d1a6-4459-8132-76c675de02d2)
![jem_enclosure-short](https://github.com/kitlab-io/micropython/assets/11626839/d29c7389-cab0-4759-974a-7385c1e580e7)

2. Open the [JEM Web App](jem.kitlab.io) or install [JEM iOS App](https://apps.apple.com/us/app/jem-by-kitlab/id1640523108)
3. Open the Web or Mobile App and Connect (may take 5 - 30 secs for App to find JEM)
4. Try out one of the features using the command line

![led-repl](https://github.com/kitlab-io/micropython/assets/11626839/a91bc51c-76dc-4e9f-afee-caa4fa510732)

5. Here is the example from the gif
```python
########### LED EXAMPLE ####################
from jemled import JemLed
led = JemLed()
led.set_color((100, 0, 0)) 
led.off()
```

## 3. REPL Coding Examples
You can run these examples by:
- Typing directly on the REPL terminal
- Or by adding code directly to main.py
- Or by adding code directly to your kit python file (ex: kits/simple/simple.py)
  
![buzz-repl_new](https://github.com/kitlab-io/micropython/assets/11626839/75552d03-03e7-4b4a-b81a-0471ff63c4e1)

**Try any of the following examples out on your repl**

```python
######## buzzer ####################
from jembuzzer import *
buzz = JemBuzzer()
buzz.start(100) # 100 hz freq
buzz.stop() # stop making sound
# try other frequencies, like 50, 100, 200, 500, 1000 ...etc

######## motion sensors (accelerometer, gyro and magnetometer) ###############
from jemimu import JemIMU
imu = JemIMU()
imu.orientation # prints out the euler angles (roll, pitch, yaw)

######## battery monitor ####################
from jembattery import JemBattery
batt = JemBattery()
batt.soc() # battery life remaining 0 - 100%

######### range / distance sensor #################
from jemrange import JemRange
range = JemRange()
range.distance # move your hand up / down over the jem2 sensor window

######### ambient light intensity sensor #########
from jemlight import JemLight
light = JemLight()
light.intensity() # move your hand up / down over the jem2 sensor window

######### pressure, temperature, humidity sensor #########
from jembarometer import JemBarometer
bar = JemBarometer()
bar.read() # outputs temperature, pressure and humidity

######### user button ###########
from drivers import button
btn = button.Button()
btn.read() # should return 0 or 1 depending if pressed

```

## 4. ESP32 MicroPython Examples
- You will most likely want to control the low level peripherals of the JEM ESP32 MCU
   + For example: gpio, i2c, pwm, timer, and adc ... etc
- This [tutorial from ESP32](https://docs.micropython.org/en/latest/esp32/tutorial/intro.html) provides a great example
- Let's try the [GPIO example](https://docs.micropython.org/en/latest/esp32/quickref.html#pins-and-gpio)
- Optional: 
   + Get a simple LED like [this](https://www.sparkfun.com/products/10632)
   + Connect the long LED lead to JEM IO4 (see pinout: https://github.com/kitlab-io/micropython/wiki/7.-JEM-Hardware-Specs#view-2)
   + Connect the short LED lead to a JEM GND Pin
- Connect to JEM on the Web App or you local terminal and type
```sh
>>> from machine import Pin
>>> p4 = Pin(4, Pin.OUT)
>>> p4.on() # LED should turn ON!
>>> p4.off() # LED should turn OFF
```
