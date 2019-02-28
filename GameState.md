Includes all adjustable game paramaters
# Properties
## players
An array of player objects.
# Methods
## setPlayerMovement
sets the movement property of a specific player
### Arguments
**id:** The id of the player you want to update
**value:** The value you want tos set for this players movement property
## setPlayerDirection
sets the direction property of a specific player
### Arguments
**id:** The id of the player you want to update
**value:** The value you want to set for this players direction property
## addPlayer
generates and adds a new player to the "players" property
### Arguments
**id:** The player id for the new player
## update
updates the gameState based on time past apply physics on movable objects
### Arguments
**dt:** The time that has passed since previous update