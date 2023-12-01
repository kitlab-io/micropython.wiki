## What is JEM?
- Pocket STEM IoT device that runs MicroPython
- Allows students and STEM enthusiasts to create their own STEM toys or experiments
- Users can create there own "kits" and user interface that runs on our KitLab mobile app or web app
- Users can share their kits with others to edit or use
- Teachers can get their students up and running in less than 60 seconds with only a phone
- Cables and Computers are optional!

## Quickstart
1. Turn on JEM with power switch

![jem-short-480](https://github.com/kitlab-io/micropython/assets/11626839/a77fde03-d1a6-4459-8132-76c675de02d2)

2. Open the [JEM Web App](jem.kitlab.io) or install [JEM iOS App](https://apps.apple.com/us/app/jem-companion-by-kitlab/id1640523108)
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

## REPL Coding Examples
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

## Sharing your Kit
This feature of JEM is in it's infancy but will be much more fully featured and user friendly soon!

1. Fork the official github repo: https://github.com/kitlab-io/micropython
2. Create your own branch off jem2 and name it with your kit name (ex: mykit)
3. Add your kit code in the jem/kits/ directory (ex: jem/kits/mykit)
   + For an example see 'jem/kits/demo' directory on the official 'jem2' branch
   + Make sure to update the 'config.kit' file in 'jem/kits' directory so it points to your kit name
4. Now open the KitLab.io Web App and nagivate to 'Custom Kit' -> Load
5. Enter your forked repo info along with the branch you want to use and click 'LOAD FROM GITHUB'
6. The Web App will load it and make it available in the 'Editor' tab as a project
7. Connect your JEM to the Web App (over BLE or Serial) and then Flash your project to JEM
8. You can share your github kit info with others and they can run your Kit code on their JEM as well



