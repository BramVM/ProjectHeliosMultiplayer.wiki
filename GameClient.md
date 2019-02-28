Prepares and starts a game loop.
* creates a gameState
* creates an inputInterface
* creates a canvasDrawer
* creates a websocket connection
* adds listeners to the websocket connection

# Methods
## start
Starts the game client, (prepares and start the game loop).
* Adds the inputInterface events and set the event handlers to update the active player in the gameState.
* Starts the game loop.

## initGameCanvas
Used to pass the canvas element to the canvasDrawer
### Arguments
**canvas:**
Should hold an html canvas element to render the game in, for example:
`gameClient.initGameCanvas(document.createElement('canvas'))`