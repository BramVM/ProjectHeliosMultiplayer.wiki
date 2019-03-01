Includes all adjustable game paramaters
# Properties
## players
An array of [player](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player) objects.
# Methods
## setPlayerMovement
sets the movement property of a specific [player](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player)
### Arguments
**id:** The id of the [player](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player) you want to update
**value:** The value you want tos set for this [player's](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player) movement property
## setPlayerDirection
sets the direction property of a specific [player](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player)
### Arguments
**id:** The id of the [player](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player) you want to update
**value:** The value you want to set for this [player's](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player) direction property
## addPlayer
generates and adds a new [player](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player) to the "players" property
### Arguments
**id:** The player id for the new [player](https://github.com/BramVM/ProjectHeliosMultiplayer/wiki/Player)
## update
updates the gameState based on time past apply physics on movable objects
### Arguments
**dt:** The time that has passed since previous update