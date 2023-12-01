## Explore the default simple kit
- JEM comes with a very bare bones 'simple' kit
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

- To let the JEM device and the mobile / web app know you want to load the 'simple' kit UI just edit the following files
   + kits/config.kit
   + kits/kit.py

- Make sure config.kit looks like this (this will let the App know while UI to load in the 'RC' tab)
```
  {
    "kit": {
      "name": "simple"
    }
  }
```

- Make sure the kit.py file looks like this
   + make sure this is included: ```from kits.simple import simple as kit```
   + This will let JEM know which kit to load when it starts up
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
- Now try out the kit UI by navigation to the 'RC' tab on the Web or Mobile JEM App

![use-simple-kit](https://github.com/kitlab-io/micropython/assets/11626839/c27722b5-3dd0-44ee-8eed-03e210bfbe06)

## Edit the kit

### Update the kit python file
- Open the ```kits/simple/simple.py``` file
- Add a function named ```led_green``` to turn the Led Green 

```python
# simple.py
from jem import jemrange, jemled
led = jemled.JemLed()
range = jemrange.JemRange()

### YOUR FUNCTION ###
def led_green():
    led.set_color( (0, 100, 0) ) # red = 0, green = 100, blue = 0

running = True
def run():
    print("simple kit started")
```

![python-file-edit](https://github.com/kitlab-io/micropython/assets/11626839/e7a3952b-bf63-47e1-be0f-72f85500a797)


### Update the kit UI file 
- Open the ```kits/simple/simple.vue``` file 
   + This is the kit UI file that shows up in the 'RC' tab on the JEM Web or Mobile App
- Find the vue code ```<v-btn @click="ledOff">LED OFF</v-btn>``` 
- Add your new button: ```<v-btn @click="ledGreen">LED GREEN</v-btn>```
- Now your vue file should look like this (only showing the buttons section of the vue file):
```js
<template>

  <div id="SimpleKitTemplate" :style="{'cursor': 'pointer'}">
  <p>Simple Kit Template</p>
  
  <!-- Example Buttons -->
  <v-btn @click="startRangeRead">{{ readRangeMsg }}</v-btn>
  <v-btn @click="ledRed">LED RED</v-btn>
  <v-btn @click="ledOff">LED OFF</v-btn>
  <v-btn @click="ledGreen">LED Green</v-btn>

```

- Now define the javascript function ```ledGreen()``` you referenced in your new button
- Scroll down till you find the existing function ```ledOff()``` in the 'methods' section of your ```<script>``` code in the vue file
- Now add a your ```greenLed()``` function so that your new code looks like this
```js
   ledOff(){
      console.log("ledOff");
      this.sendCommand("kit._kit.led.off()")
    },

    ledGreen(){
      // this code will tell JEM to execute the led_green function you defined in simple.py called 'led_green'
      console.log("ledGreen");
      this.sendCommand("kit._kit.led_green()")
    },
```

![vue-file-edit](https://github.com/kitlab-io/micropython/assets/11626839/d8a7b785-7d12-4991-8a9a-1034aa40d027)


- Great, assuming you did all that, your new simple.vue file should look like this
```js
<template>

  <div id="SimpleKitTemplate" :style="{'cursor': 'pointer'}">
  <p>Simple Kit Template</p>
  
  <!-- Example Buttons -->
  <v-btn @click="startRangeRead">{{ readRangeMsg }}</v-btn>
  <v-btn @click="ledRed">LED RED</v-btn>
  <v-btn @click="ledOff">LED OFF</v-btn>

  <!-- Range Sensor -->
  <v-progress-linear v-model="range" color="blue" height="25"> {{ range }} </v-progress-linear>
    
  </div>
</template>

<script>
const startReadRangeMsg = "Start Range Sensing";
const stopReadRangeMsg = "Stop Range Sensing";

module.exports = {
  name: 'SimpleKitTemplate',
  props: ['parent'],

  data: () => ({
    range: 0,
    resp: "",
    //range slider
    rangeTimer: null,
    readRangeMsg: startReadRangeMsg,

  }),

  mounted(){
    console.log('starting demo kit');
    this.parent.device.rcService.handleAuxResp = this.kitAuxRespHandler;
  },

  methods: {

    kitAuxRespHandler(resp){
      let strResp = new TextDecoder().decode(resp);
      this.resp = this.resp.concat(strResp);
      console.log("message from JEM: " + this.resp);
    },
    
    ledRed(){
      console.log("ledRed");
      this.sendCommand("kit._kit.led.set_color((100,0,0))")
    },
    
    ledOff(){
      console.log("ledOff");
      this.sendCommand("kit._kit.led.off()")
    },

    async startRangeRead()
    {
      if(this.readRangeMsg == startReadRangeMsg)
      {
        this.readRangeMsg = stopReadRangeMsg;
        this.rangeTimer = setTimeout(()=>{this.readRange();}, 100);
      }
      else 
      {
        this.readRangeMsg = startReadRangeMsg;
        clearTimeout(this.rangeTimer);
      }
    },
    
    async readRange()
    {
      if(this.readRangeMsg == stopReadRangeMsg)
      {
        let resp = await this.parent.device.rcService.sendEvalCommand("kit._kit.range.distance");
        console.log("readRange = " + resp);
        this.range = parseInt(resp);
        this.rangeTimer = setTimeout(()=>{this.readRange();}, 50);
      }
    },

    sendCommand(cmdStr){
      this.parent.device.rcService.sendCommand(cmdStr);
    },
  }
}
</script>

```

### Flash Code to JEM
- After editing the simple.py and simple.vue files update JEM with this new code by clicking the 'FLASH TO JEM' button
- Open the File Explorer to the left and scroll down to the bottom and click the 'FLASH TO JEM' button
- After Flashing is complete, wait about 10 seconds and navigate to the 'RC' tab to see the changes you made visible

![flash-code](https://github.com/kitlab-io/micropython/assets/11626839/75477b0a-b8e0-4827-8112-6c8656581a1a)

### Styling your kit vue file
- Currently kitlab.io uses [vue2 javascript framework](https://v2.vuejs.org/)
- **IMPORTANT:** 
   + The JEM App currently cannot process raw css styles correctly in your kit vue file
      + In other words if you add a ```<style> </style>``` section in your vue file it will mostly be ignored
   + To style your kit use the [vue2 object style syntax](https://v2.vuejs.org/v2/guide/class-and-style) instead



