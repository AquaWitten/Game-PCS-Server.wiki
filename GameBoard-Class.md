The class called GameBoard contain the majority of the functions of the server. Other classes will be instantiated in the gameboard class and from there they will be used to work the game. All important variables and objects are contained in the GameBoard class, for example the different cards, the cities and the markers are all created and instantiated in the gameBoard class. In order to keep everything in the GameBoard class static we create a static instance of the gameBoard class and sets it equals to itself. This way it is also possible to refer to anything in the class through using GameBoard.gameBoard.

= Document Title
:toc:
:toc-placement!:

toc::[]

##Methods

###activateEpidemicCard
When an epidemic card is drawn from the player deck pile this method will be called. First in this method, like other methods that at some point will add disease cubes to a city, it will go through all the cities in a for-loop and set the recentOutbreak boolean to false, you can read more about this booleans function in the [[city class|City Class]].

Afterwards the method goes through the different stages of an epidemic card: Increase, Infect, Intensify.
Increase increases the infection rate. Infect moves a card from the bottom of the infection deck to the discard pile and adds cubes. Intensify shuffles the discard pile and places it on top of the infection deck.

###drawInfectionCard
This method is called in order to draw an infection card. Just like in the activateEpidemicCard method the recentOutbreak boolean is reset on all the cities. Thereafter the infection will be done, this is done when the method goes through an array containing all the cities looking for a city with a name that matches the one on the card, see [[infectioncard class|InfectionCard Class]] for more information on the card. When this is done the addCube method in the [[city class|City Class]] is called on the correct city. Lastly the card drawn is moved to the discard pile.

###checkWin
This method checks if the players have completed the win conditions of the game, and if they have it sets the gameWon boolean to true. The game is won when the players have created all 4 cures, therefore the method is called to check everytime the players create a cure.

###checkLose
Since the game can be lost in more than one way, there are several checklose methods. One method checks if the players have run out of not used cubes, another checks if there are any cards left in the player deck. Then there is a method for the infection marker and the outbreak marker. These methods are called at appropriate times.

###instantiateDecks
In this method both the player deck and the infection deck is created. The player deck is at this point only made up of city cards. The cards are created in the method and placed in an array called player deck containing all the cards.
The same happens with the infection deck, the card objects are created and placed in the infection deck. Both decks are also shuffled after they have been created. For more information on the different cards see their respective classes: [[PlayerCard Interface|PlayerCard Interface]], [[CityCard Class|CityCard Class]] and [[InfectionCard Class|InfectionCard Class]].

###instantiateCities
This is where all the cities are created and placed in the allCities array. To read more about the cities see [[City Class|City Class]].

###getters and setters
For most of the variables there are some getters and/or setters.

###setupPhase
This method is run prior to the beginning of the actual game. It takes care of the various setups of the game before it can start. This includes things such as placing the initial research station on Atlanta, handing out cards to players and shuffling the epidemic cards into the player deck and doing the initial infection of 9 cities.