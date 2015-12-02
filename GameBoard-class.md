##Information

The class called GameBoard contain the majority of the functions of the server. Other classes will be instantiated in the gameboard class and from there they will be used to work the game. All important variables and objects are contained in the GameBoard class, for example the different cards, the cities and the markers are all created and instantiated in the gameBoard class. In order to keep everything in the GameBoard class static we create a static instance of the gameBoard class and sets it equals to itself. This way it is also possible to refer to anything in the class through using GameBoard.gameBoard.

##Methods

###activateEpidemicCard
When an epidemic card is drawn from the player deck pile this method will be called. First in this method, like other methods that at some point will add disease cubes to a city, it will go through all the cities in a for-loop and set the recentOutbreak boolean to false. 