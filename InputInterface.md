This class listens to keyboard events and tells us what the user wants to do.

# Methods:
* **start** : start listening to input# Public 

# Properties:
* **direction**: Keeps track of the direction the user wants to go (based on key events). Possibilities 0 - 7, 0 is up each increment in number represents 45° clockwise.
* **movement**: Keeps track wether the user is moving (based on key events). true or false
* **sendDirectionUpdateToServer**: Here you can provide a callback function for when direction is changed
* **sendMovementUpdateToServer** : Here you can provide a callback function for when movement is changed