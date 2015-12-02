The class called GameBoard contain the majority of the functions of the server. Other classes will be instantiated in the gameboard class and from there they will be used to work the game. All important variables and objects are contained in the GameBoard class, for example the different cards, the cities and the markers are all created and instantiated in the gameBoard class. In order to keep everything in the GameBoard class static we create a static instance of the gameBoard class and sets it equals to itself. This way it is also possible to refer to anything in the class through using GameBoard.gameBoard.

##Methods

###activateEpidemicCard
When an epidemic card is drawn from the player deck pile this method will be called. First in this method, like other methods that at some point will add disease cubes to a city, it will go through all the cities in a for-loop and set the recentOutbreak boolean to false, you can read more about this booleans function in the [[City class|City class]].

Afterwards the method goes through the different stages of an epidemic card: Increase, Infect, Intensify.
Increase increases the infection rate. Infect moves a card from the bottom of the infection deck to the discard pile and adds cubes. Intensify shuffles the discard pile and places it on top of the infection deck.

###drawInfectionCard
This method is called in order to draw an infection card. Just like in the activateEpidemicCard method the recentOutbreak boolean is reset on all the cities. Thereafter the infection will be done, this is done when the method goes through an array containing all the cities looking for a city with a name that matches the one on the card, see [[InfectionCard class|InfectionCard class]] for more information on the card. When this is done the addCube method in the [[City class|City class]] is called on the correct city. Lastly the card drawn is moved to the discard pile.