DiscoveryController.cs - The battle phase is handled by this file. It handles the discovery phase of the game.
Functions:  
1). ESKAPE opens game menu;  
2). Clicking the mouse will attack the location that mouse is over   
It draws the game during attacking phase.

DeploymentController.cs - class which controls the players actions
during the deployment phase.

EndingGameController.cs is responsible for managing the interactions at the end of a game.
It draws the end of the game screen, shows the win/lose state.
It handles input during the end of a game. 

GameController.cs is responsible for controlling the game,
managing user input, and displaying the current state of the
game.

UtilityFunctions.cs includes a number of utility methods for
drawing and interacting with the Mouse.

GameLogic.cs is responsible for logic of the game. (Sounds like tautology, but nothing to say more)

MenuController.cs handles the drawing and user interactions
from the menus in the game. These include the main menu, game
menu and the settings menu.

HighScoreController.cs controls displaying and collecting high score data.

GameStates.cs represents the state of the Battleships game play.
This is used to control the actions and view displayed to
the player.

GameResources.cs loads and sets up resources needed for the game (e.g. sounds, fonts, images etc.)

AIHardPlayer.cs is a type of player. This AI will know directions of ships
when it has found 2 ship tiles and will try to destroy that ship. If that ship
is not destroyed it will shoot the other way. Ship still not destroyed, then
the AI knows it has hit multiple ships. Then will try to destoy all around tiles
that have been hit.

TileView.cs - enum of the values that are visable for a given tile.

Tile.cs - knows its location on the grid, if it is a ship and if it has been 
shot before

ShipName.cs - enum for the names of all ships in the game (e.g. submarine, battleship, etc.)

Ship.cs - class describing a ship. It has all the details about itself. For example the shipname,
size, number of hits taken and the location. Its able to add tiles,
remove, hits taken and if its deployed and destroyed.

SeaGridAdapter.cs -  allows for the change in a sea grid view. Whenever a ship is
presented it changes the view into a sea tile instead of a ship tile.

SeaGrid.cs - controls grid upon which the ships are deployed.
The grid is viewable via the ISeaGrid interface as a read only
grid. This can be used in conjuncture with the SeaGridAdapter to 
mask the position of the ships.

ResultOfAttack.cs - enum for variety of attack results (e.g. hit, miss, destroyed, etc.)

Player.cs - class describing player. Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if
all ships are deployed and if all ships are detroyed. A Player can also attach.

ISeaGrid.cs class which defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

Direction.cs - enum which describes position in which a ship is oriented.

BattleShipsGame.cs - controls a big part of the game. It will add the two players
to the game and make sure that both players ships are all deployed before starting the game.
It also allows players to shoot and swap turns between player. It will also check if players 
are destroyed. 

AttackResult.cs gives the result after a shot has been made.

AIPlayer.cs- class which describes an artificially intelligent player. It can readomly deploy ships, it also has the
functionality to generate coordinates and shoot at tiles

AIOptions.cs - enum which keeps all AI levels (e.g. easy, medium, hard)

AIMediumPlayer.cs class which describes a type of AIPlayer where it will try and destroy a ship
if it has found a ship. 

