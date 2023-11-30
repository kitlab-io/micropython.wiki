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
### Add more python code
- Open the kits/simple/simple.py file
- Add a function to turn the Led Green

### Add a button
- Open the kits/simple/simple.vue file 
   + This is the kit UI file that shows up in the 'RC' tab on the JEM Web or Mobile App
- Add a button to call the Led Green function you added in simple.py (see previous section)
