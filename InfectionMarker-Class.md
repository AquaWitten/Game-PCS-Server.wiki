The infection marker contains two variables, an int: infectionDegree and an array of ints: infectionRate[]. The array contains the different infection rates of the game, while the infection degree represents the current position in the array that is in use, starting from position 0 which is 2. The in order to move up the infection rate you must increase the infection degree.

##Methods

###IncreaseInfectionRate
As mentioned before in order to increase the infection rate, the program will increase the value of the infection degree variable by 1. This is done in this method in a small if statement making sure it does not go over the max of the array.

###getters
There are simple getters here, however the getter for the infection rate is modified to return the current infection rate, meaning the value on the position fitting the value in the infection degree variable.

[[Click here to return to the home page.|Home]]