The city class contains information about the city's name, color, number of different disease cubes, whether there is a research station on the city or not and the names of neighbor cities. 

##Methods

###outbreak
The outbreak method is called when the conditions for an outbreak is fulfilled. The method will first increase the outbreak marker by one, then it will start the actual outbreak.
First it checks the color of the outbreak and then it sets the recent outbreak boolean of the appropriate color to true, this is done to prevent a chain of outbreaks between two cities which would end the game instantly. Then it goes through the array containing the name of all the neighbor citites, and one by one find the city in the array containing all the cities and adding cubes using the add cube method. This is done until all neighbor cities have gotten a cube.

###removeCube
The remove cube method will check the color of the cube the player wishes to remove and then remove the correct amount after checking whether the cure has been made or not. The cubes a put back into the not used cubes pile.

###addCube
The add cube method takes both a color and a number of cubes added, this is because there sometimes will be added more than one cube. Then the method check the color and runs the appropriate code, however it also checks if the disease has been exterminated before adding cubes, since this would prevent the disease from appearing again. For more on the extermination of the diseases look at the [[CureMarker Class|CureMarker Class]].
Then the method moves the cubes from the not used pile to the city the method was called on. Afterwards the method will check if there are more than 3 disease cubes of the color on the city, which would cause an outbreak. If this is the case then the method move any excess cubes back to the not used pile and runs the outbreak method on the city. After everything is done, it runs the check lose method that you can read about in the [[GameBoard Class|GameBoard Class]].

###resetRecentOutbreak
This method is called whenever there is a new session of cubes being added. It resets the 4 colors' recent outbreak booleans to false.

###placeResearchStation
This method is called when a player places a research station on a city, it moves a station from the not used pile to the city.

###getters and setters
There are getters and setters for most of the variables in the city in order for the other classes to get information out of the city class.

[[Click here to return to the home page.|Home]]