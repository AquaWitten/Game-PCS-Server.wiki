This class is used to store information about the player. Each client will have their own instance of this class, which will represent them in the game.

#Methods
A list of methods that this class contains

##moveToNeighbor
Takes a [[City targetCity|City Class] as argument. Will check if the target city is a neighbor city. If it is, will change the players currentCity variable to the targetCity variable.

##moveToCardOnHand
Takes a [[City targetCity|City Class] and an integer, representing the position of the paymentcard in the players cardhand, as arguments. Will check if player has that card. If he does will change the players currentCity variable to the targetCity variable.

## moveUsingCurrentCityCard
Takes a [[City targetCity|City Class] and an integer, representing the position of the paymentcard in the players cardhand, as arguments. Will check if player has that card and if it matches the name of the currentCity varaible. If it does will change the players currentCity variable to the targetCity variable.

##moveBetweenResearchStations
Takes a [[City targetCity|City Class] as argument. Will check if the currentCity has a research station and if targetCity has a research station. If it does, will change the players currentCity variable to the targetCity variable.

##createCure
Takes a [[CureMarker|CureMarker Class] and an array of [[CityCards|CityCard Class]] as argument. If the array of cards match cards on the players cardHand, will remove the cards and set the cureMarker's variable hasCure to true.

##discardCard
Will remove card from the players hand based on the integer passed in, when the method is called.

##buildResearchStation
Takes an integer representing the position of the paymentcard in the players cardhand as argument.
If the card matches the currentCity name, it will build a researchStation on currentCity

##removeCube
Takes a String color as argument. This color represents the type/color of cube that is to be removed.
Removes on cube of color from currentCity.

##drawCard
Check if there are more cards in player deck, if there are draw a card from the player deck. If the card is an Epidemic card, call activeEpidemic method in the [[GameBoard|GameBoard Class]]. If the card is not an Epidemic card, add it to players hand and remove the card from player deck.

##Getters and Setters
These are used to change variables or to get the value of these variables.

[[Click here to return to the home page.|Home]]