Alternative CameraManipulator for gepetto-viewer. The TrackballManipulator is still the default manipulator, but you can now switch to the keyboard manipulator by pressing '2' and go back to Trackball manipulator with key '1'.

The KeyboardManipulator let you control the camera as a 6D free-flyer with keyboard and mouse, like in most first-person games or applications : 
- arrow key or zqsd (or wasd for qwerty keyboard) for forward, backward, left and right translation
- a/e (q/e for qwerty keyboard) for roll rotation
- space/c for up/down rotation
- mouse (with left button) for yaw/pitch rotation

- h or ? display the command.

The implementation should be independant of the keyboard layout (azerty/qwerty) and use the active one when Gepetto-viewer window is build. (need to test it on other computer).