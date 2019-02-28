Prepares and starts a game loop.
* creates a [gameState](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/GameState)
* creates an [inputInterface](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/InputInterface)
* creates a [canvasDrawer](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/CanvasDrawer)
* creates a websocket connection
* adds listeners to the websocket connection

# Methods
## start
Starts the game client, (prepares and start the game loop).
* Adds the [inputInterface](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/InputInterface) events and set the event handlers to update the active player in the [gameState](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/GameState).
* Starts the update loop.

## initGameCanvas
Used to pass the canvas element to the [canvasDrawer](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/CanvasDrawer)
### Arguments
**canvas:**
Should hold an html canvas element to render the game in, for example:
`gameClient.initGameCanvas(document.createElement('canvas'))`

## updateLoop
* calls the [gameState](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/GameState) update function
* renders the game with [canvasDrawer](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/CanvasDrawer)