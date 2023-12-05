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