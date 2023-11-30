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
   + specifically you want this line to be in there: ```from kits.simple import simple as kit```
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
- Now try out the kit UI by navigation to the 'RC' tab on the Web or Mobile JEM App

![use-simple-kit](https://github.com/kitlab-io/micropython/assets/11626839/c27722b5-3dd0-44ee-8eed-03e210bfbe06)

## Edit the kit
