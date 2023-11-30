# Welcome to the Kitlab.io JEM micropython wiki!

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
### Connect and Edit the example simple kit
- Besides the default 'demo' kit, JEM comes with a very bare bones 'simple' kit
```text
# this is what your jem should have in it's kits directory
/kits
   demo/
   simple/
      __init__.py
      simple.py
      simple.vue
   config.kit
```
- The simple kit is just a demo showing how to use the LED and Range sensor on JEM
- But it's also an example of how you can make a kit without any extra hardware (just JEM!)
- If you are using a new JEM you should be able to connect via the Mobile or Web app and navigate to the 'RC' tab
- The 'RC' tab should show a simple UI with some buttons to control the LED

![use-simple-kit](https://github.com/kitlab-io/micropython/assets/11626839/c27722b5-3dd0-44ee-8eed-03e210bfbe06)


#### If Simple UI not showing up
- To let the JEM mobile or web app know you want to load the 'simple' kit UI just edit the files
   + kits/config.kit
   + kits/kit.py
   + Make sure config.kit looks like this
```
  {
    "kit": {
      "name": "simple"
    }
  }
```
   + Make sure the kit.py file looks like this
```python
# kit.py
# Each kit must provide kit.py
# main.py will look from kits/kit.py in order to run kit
from kits.simple import simple as kit
import _thread

class Kit:
    def __init__(self):
        self._kit = kit

    def start(self):
        self._kit.running = True
        _thread.start_new_thread(self._kit.run, ())

    def stop(self):
        # this should stop the window.run method
        self._kit.running = False
```
- Feel free to edit the **simple.py** or **simple.vue** files to add new functionality to your JEM simple kit

## Creating your own Kit
- KitLab.io allows JEM users to create their own Kits or build / buy Kits built by others.
- Creating your own Kit with just JEM is easy.
- The Steps below highlight how to make a Kit just using JEM alone.
- You can create your own hardware or electronics and connect them to JEM and make that a Kit as well.
- Examples of Kits include a quadcopter / drone, remote Control car, neopixel LED panel, BLE motion controller ...etc

### Create custom Kit Steps
NOTE: This assumes you are using the KitLab.io Web App to edit files on JEM (you can use the Mobile App as well)
1. Add a folder with your Kit name in your JEM **kits** directory, for example **'mykit'**
   + Add the following files 'mykit.py', 'mykit.vue' and '\_\_init\_\_.py' to your new **'mykit'** directory
2. Your kits directory should now look like this
   + NOTE: the python and vue files must have the same file name
   + NOTE: **'\_\_init\_\_.py'** should be empty for this test but it must be included
```text
/kits
   demo/
   simple/
   mykit/
      __init__.py
      mykit.py
      mykit.vue
   config.kit
```
3. Update the **/kits/config.kit** file with your kit "name"
```
  {
    "kit": {
      "name": "mykit"
    }
  }
```
4. Add some code to your **'mykit.py'** file
```python
# this code was copied from the default jem demo.py kit file
from jem import jemled
led = jemled.JemLed()


def led_red():
    led.set_color((100, 0, 0))


def led_blue():
    led.set_color((0, 0, 100))


def run():
    print("Demo Kit start, nothing to do except use the mobile App")
```

5. Your User Interface file **mykit.vue** is important since it's an interface you design to allow users to use the mobile app or web browser to interact with JEM using elements like buttons, sliders and other interactive options
   + That's right, you can design a controller for your JEM and we will run it for you on our web or mobile app! 
   + This feature uses the popular vue.js framework which makes creating things like buttons, sliders and other graphics easy
      + But, you can always use good old html and javascript as well
   + You can then tie the buttons or other elements you add to execute specific micropython functions on JEM
   + You can also exploit your mobile app motion sensor to create a remote controller for Kits like RC Cars, drones or just to change the behavior of JEM with the motion of the phone
```js
/*
  This is an example vue file you can use for your 'mykit' kit
  It includes button to call the functions defined in your 'mykit.py' file
*/
<template>
    <div id="MyKit" :style="{'cursor': 'pointer'}">
    <p>MyKit</p>
  
      <!---- Move Buttons ----->
      <v-btn depressed v-on:click="led_blue"> LED BLUE </v-btn>
      <v-btn depressed v-on:click="led_red"> LED RED </v-btn>
      <v-btn depressed v-on:click="say_hello"> SAY HELLO </v-btn>

    </div>
  </template>
  
  <script>
  module.exports = {
    name: 'MyKit',
    props: ['parent'], // an interface to main kitlab app; provides interfaces to the device and other services
    components: {
      // todo
    },
    data: () => ({
      kitReady: false,
    }),
  
    mounted(){
      this.parent.device.rcService.handleResp = this.kitResponseHandler
      this.kitReady = true;
    },
  
    methods: {
      kitResponseHandler(resp){
         console.log("mykit got something from JEM: " + resp); // we can setup jem to send the UI specific messages over BLE
      },
  
      led_red(){
        this.parent.device.send("kit._kit.led_blue()\r\n") // send command to execute function in your kit
      },

      led_blue(){
        this.parent.device.send("kit._kit.led_red()\r\n") // you will see these commands show up in the 'REPL' tab
      },

      say_hello(){
        this.parent.device.send("print('hello from mykit!')\r\n"); // send raw micropython repl command
      },
    }
  }
  </script>
```
6. Make sure your kits/kit.py file looks like this
```python
# kit.py
# Each kit must provide kit.py
# main.py will look from kits/kit.py in order to run kit
from kits.mykit import mykit as kit
import _thread

class Kit:
    def __init__(self):
        self._kit = kit

    def start(self):
        self._kit.running = True
        _thread.start_new_thread(self._kit.run, ())

    def stop(self):
        # this should stop the window.run method
        self._kit.running = False
```

7. After you have edited your files on the KitLab.io Mobile or Web Editor, flash them to JEM
8. Reconnect to JEM using the Mobile App
   + Note: some features such as using phone motion are not available on the Web App
9. Wait for your JEM to connect and sync and then navigate to the **RC** tab to see that your UI is now available to use

### Some notes on styling your kit vue file
- Currently kitlab.io uses vue2 framework
- Custom kit vue files are vue components that are loaded during runtime and currently cannot process raw css styles correctl
- To style your kit use the [vue2 object style syntax](https://v2.vuejs.org/v2/guide/class-and-style)


## Publishing and Sharing your Kit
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



