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

- To let the JEM mobile or web app know you want to load the 'simple' kit UI just edit the following files
   + kits/config.kit
   + kits/kit.py

- Make sure config.kit looks like this
```
  {
    "kit": {
      "name": "simple"
    }
  }
```

- Make sure the kit.py file looks like this
   + make sure this is included: ```from kits.simple import simple as kit```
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
### Add a function to the python kit file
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

### Call that function from the kit UI file 
- Open the ```kits/simple/simple.vue``` file 
   + This is the kit UI file that shows up in the 'RC' tab on the JEM Web or Mobile App
- Find the vue code ```<v-btn @click="ledOff">LED OFF</v-btn>``` 
- Add your new button: ```<v-btn @click="ledGreen">LED GREEN</v-btn>```
- Now your vue file should look like this (only show the buttons section of the vue file):
```js
<template>

  <div id="SimpleKitTemplate" :style="{'cursor': 'pointer'}">
  <p>Simple Kit Template</p>
  
  <!-- Example Buttons -->
  <v-btn @click="startRangeRead">{{ readRangeMsg }}</v-btn>
  <v-btn @click="ledRed">LED RED</v-btn>
  <v-btn @click="ledOff">LED OFF</v-btn>
  <v-btn @click="ledGreen">LED Green</v-btn>

....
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

- Great, assuming you did all that, your new simple.vue file should look like this
```js
<template>

  <div id="SimpleKitTemplate" :style="{'cursor': 'pointer'}">
  <p>Simple Kit Template</p>
  
  <!-- Example Buttons -->
  <v-btn @click="startRangeRead">{{ readRangeMsg }}</v-btn>
  <v-btn @click="ledRed">LED RED</v-btn>
  <v-btn @click="ledOff">LED OFF</v-btn>
  <v-btn @click="ledGreen">LED Green</v-btn>

  <!-- Color Slider -->
  <input type="range" min="0" max="360" v-model="hue" @input="setColorFromSlider">    
  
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
    
    //freq slider
    rangeTimer: null,
    prevBuzzFreq: null,
    buzzFreq: 0,
    buzzSlider: 0,
    sliderValue: 0,
    readRangeMsg: startReadRangeMsg,
    //color picker
    hue: 0, // Initial hue value
    selectedColor: 'rgb(255, 0, 0)', // Initial color

  }),

  mounted(){
    console.log('starting demo kit');
    this.parent.device.rcService.handleAuxResp = this.kitAuxRespHandler;
  },

  methods: {
    
  // send color to JEM via Bluetooth rc service
  sendColorFromSlider(colorStr) //ex: colorStr = 'rgb(100, 100, 0)'
  {
    let rgb = colorStr.substr(3); //get '(r,g,b)' from 'rgb(r,g,b)'
    let cmd = `kit._kit.led.set_color(${rgb})`;
      if(this.sendTimer)
        clearTimeout(this.sendTimer);
      this.sendTimer = setTimeout(()=>{this.sendCommand(cmd)}, 100);
  },
  
  // color updates from slider
  setColorFromSlider() {
    // Convert hue to RGB
    this.selectedColor = this.hslToRgb(this.hue / 360, 1, 0.5);
    console.log("setColorFromSlider: " + this.selectedColor);
    this.sendColorFromSlider(this.selectedColor);
  },

  hslToRgb(h, s, l) {
    let r, g, b;
    if (s == 0) {
      r = g = b = l; // achromatic
    } else {
      const hue2rgb = (p, q, t) => {
        if (t < 0) t += 1;
        if (t > 1) t -= 1;
        if (t < 1/6) return p + (q - p) * 6 * t;
        if (t < 1/2) return q;
        if (t < 2/3) return p + (q - p) * (2/3 - t) * 6;
        return p;
      };
      const q = l < 0.5 ? l * (1 + s) : l + s - l * s;
      const p = 2 * l - q;
      r = hue2rgb(p, q, h + 1/3);
      g = hue2rgb(p, q, h);
      b = hue2rgb(p, q, h - 1/3);
    }
      return `rgb(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)})`;
  },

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

    ledGreen(){
      console.log("ledGreen");
      this.sendCommand("kit._kit.led_green()")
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
