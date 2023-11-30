### JEM MicroPython Examples
You can run these examples by:
- typing directly on the REPL terminal
- adding code directly to main.py
- adding code directly to your kit python file (ex: demo.py)
  
```python
######## jem2 rgb (multi color) led ####################
from jemled import JemLed
led = JemLed()
red = (0xFF, 0x00, 0x00) # (red, green, blue)
led.set_color(red) # set color to RED
led.off() # set led OFF

######## jem2 buzzer ####################
from jembuzzer import JemBuzzer
buzz = JemBuzzer()
buzz.start(100) # 100 hz freq
buzz.stop() # stop making sound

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