This class listens to keyboard events and adds simple events to the doc. 

## Methods:
* **startListening** : start listening to input
* **onMovementChange** : eventHandler for when the user wants to stop/start moving
* **onDirectionChange** : eventHandler for when the direction changes in which the user wants to move

## Properties:
* **direction**: Keeps track of the direction the user wants to go (based on key events). Possibilities 0 - 7, 0 is up each increment in number represents 45° clockwise.
* **movement**: Keeps track wether the user is moving (based on key events). true or false
