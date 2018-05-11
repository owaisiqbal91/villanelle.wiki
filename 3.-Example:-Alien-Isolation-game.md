##### Table of Contents

* [Overview of the example](#overview)
* [Defining state](#state)
* [Define the behavior trees](#bts)
* [User Interaction](#userinteraction)
* [Running the world](#world)
* [Other framework functions](#framework-functions)

### <a name="overview"></a>Overview of the example
We will use an example of an escape game where the player is someone on a spaceship trying to escape from a hostile alien. The player can only do so once they collect two crew cards and make their way to the exit elevator. The alien will try searching randomly for the player and eat them once it encounters them.

### <a name="state"></a>Defining state
We start out by defining the world state of our game. We specify an alien agent by calling `addAgent`. Next, we add our two crew cards as items to the game (`addItem`).
We then define the variables and their initial values which we will be using for the game.
* Location for both the crew cards
* Location for the alien
* Destination location where the alien is currently heading towards
* Location for the player
* Count of the number of crew cards the player has

### <a name="bts"></a>Define the behavior trees
Our autonomous agent is the alien character. We want the alien to search around the spaceship for the player, and eat the player (trigger the end game) if it happens to be in the same room. One way of modelling this is to first check to see if the alien can eat the player - this would be done by having a Precondition requiring both the alien and the player to be in the same room. If this Precondition succeeds, we can carry out the effects of the eat action, which is triggering the end game lose scenario.  
If this check fails, the alien would search for the player. The alien would move towards a randomly selected destination on the spaceship. It will set a new destination to move towards once it reaches its current one.  
We can do the search by having a Precondition to check if it has reached its current destination. The effect of this would be to set a new random destination. If this Precondition fails, it means the alien has not reached its current destination, and will then call a pathfinding API to get the next adjacent room to go to in order to reach its destination. We can use a selector for this.  
  
We will also combine the eat and the search trees with a selector. This will ensure that we first check if it is a lose scenario for the player, and if not, we can proceed by moving the alien towards its destination.  
  
Thus, the overall behavior tree for the alien would look like this:
* Selector  
  * Precondition (location_of_alien == location_of_player)  
    * Effect: game over!  
  * Selector  
    * Precondition (location_of_alien == destination_of_alien)  
      * Effect: set the destination_of_alien to a new random destination  
    * Precondition (true)  
      * Effect: set the location_of_alien to the next location given destination_of_alien  

Note: The code has a combined the second selector with a sequence to also check and eat the player. This is to handle the scenario in which the alien would end up in the same room as the player when it moves to the next location.

### <a name="userinteraction"></a>User Interaction
The author can specify the user interaction (description text, user actions and their effects) in terms of behavior trees. This allows the author to combine conditions and also add logic to the effects of the user actions.  
For example, let’s say we want to display some text when the player enters the engine room and also provide the player with some actions. We can model that by having a high level Precondition checking if the current location of the player is the engines room.  
* Precondition (location_of_player == engines)  
  * displayDescriptionAction: “You enter the engines room. It is dark except for the blinking dim red lights on the consoles.”  
  * addUserAction: “Make your way to the cockpit.”  
    * Effect: location_of_player == cockpit  
We can use these kind of trees to provide the user with actions of picking up the crew cards when the player is in the same room. The effects of these actions would then have a behavior tree checking if the player has collected the required two crew cards, and if so, it would then display a text to the player stating that they can now escape the spaceship if they make their way to the exit elevator.  

### <a name="world"></a>Running the world
The player user action is executed using `executeUserAction` and the next `worldTick` is invoked, which goes through all the agent behavior trees and then all the user interaction trees. The results of this next world tick is given to the author in a `userInteractionObject`.

### <a name="framework-functions"></a>Other framework functions
The framework also provides some basic location graph and pathfinding APIs which are used for navigation by the alien.