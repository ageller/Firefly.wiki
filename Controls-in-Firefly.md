## Flying with the mouse

When you launch Firefly in the default configuration, you can use the mouse to rotate your view and zoom in and out.  To rotate the view, left click and drag.  To zoom, use the mouse wheel (or two-finger scroll).  The default view uses the "Trackball controls" from the three.js library.  Within this Trackball mode, your center is fixed.  You are always looking toward that center. And you can rotate your view around that center. 

Similar intuitive controls should work on a mobile device, though this has not been fully tested.

If you use the user interface (see below) to uncheck the center "Lock" button, or you provide your own initial camera rotation using the python tool (see [here](https://github.com/ageller/Firefly/wiki/Python-Data-Converter)).  You will switch to the "Fly controls" from the three.js library.  Fly controls utilize the keyboard:

* **WASD** move, 
* **R|F** up|down, 
* **Q|E** roll, 
* **up|down** pitch, 
* **left|right** yaw.

Fly mode gives you more freedom to move about.  You are not constrained to a center position as you are in Trackball mode.  

One workflow could be to switch to Fly controls.  Fly around to a region of interest.  Then click the "Lock" button on the user interface (see below).  This switched you to Trackball mode and locks the center on your region of interest.  Within Trackball model, you can now view that region of interest from any angle, while always facing it. 

## User Interface

![User Interface](https://github.com/ageller/Firefly/blob/master/src/docs/UI.png)
