## Flying with the mouse or keyboard

When you launch Firefly in the default configuration, you can use the mouse to rotate your view and zoom in and out.  To rotate the view, left click and drag.  To zoom, use the mouse wheel (or two-finger scroll).  The default view uses the "Trackball controls" from the three.js library.  Within this Trackball mode, your center is fixed, but can be moved with a right-click and drag.  You are always looking toward that center. And you can rotate your view around that center. 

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

Firefly also contains a user interface (pictured above) that enables further control over what data is displayed.  (This Controls interface is fully customizable, from within the python data converter; see (here)[https://github.com/ageller/Firefly/wiki/Python-Data-Converter]).

Within this Controls, you will see the following:

### The top bar

This contains the word Controls and an X or "hamburger" symbol.  Click in here to show or hide the Controls panel.

### Fullscreen

Click on the green Fullscreen button to resize the window into fullscreen mode.  Use the escape key to go back to the previous view. 

### Take Snapshot

This button will take a snapshot of the current view (without the Controls panel).  There are two text boxes with numbers that you can change (here showing 1920, 1200).  These define the width and height, respectively of the snapshot.  When you click this button, you should be prompted to download the snapshot as a png file.  This feature may work best in Firefox.  

### Reset

Click this button to reset all values to the defaults that were used when Firefly launched.

### Camera Controls

Upon startup this sub-panel will be collapsed (of the same size as the previous three buttons).  Click on the downward facing arrow on the right side to expand the sub-panel, as shown in the image above.  Within the Camera Controls, you will see the current values of the Center, Camera and Rotation.  These are updated as you change the view (with your mouse or keyboard; see above).  You cannot edit these fields directly.  

Next to the Center text boxes, you will see a checkbox labelled "Lock".  This will allow you to switch between Trackball and Fly controls.  Please see the first section in this page for more details.

Below, you will see three buttons.  "Save" allows you to mark the current location, which you can return to if you click the "Reset" button.  "Recenter" resets only the center back to the initial value (or the previous save, if clicked). 

Below those buttons, is the "Friction" slider and text entry box.  For Trackball mode, this controls the rate that the camera stops moving after you release the mouse.  For Fly mode this controls the speed that you move around while pressing the keyboard control buttons.  

Finally, there is a "Stereo" checkbox, slider and text entry box.  If you click the checkbox, the renderer changes to stereoscopic side-by-side mode.  The slider and text entry box controls the separation between the cameras in the stereoscopic mode.  This can be used with a 3D display and glasses that can overlay the two images to produce a 3D image.