In order to communicate with a client it is necessary to establish a communications line. This is done by creating a new thread of the class for each connecting client. This way they will be managed simultaneous instead of one at a time.

# Methods
Methods that are included in this class.

## run
"main" method of the class and is executed when .start() is called on the tread.
This is where most other methods are called from and is also where input and output streams are instantiated.
The main task that this method performs is reading input from the client and converting it to an array of String for easier handling.

## inLobby
This methods is used during the lobby phase of the game and is responsible for handling the client commands contained in the String array.
Depending on what data[0] contains, will either make changes to the lobbyState object, which is shared by all clientConnections, or send requested information to the client.

## inGame
Works much like the inLobby() method but instead handles all communication during the play phase of the game.
When the client performs an action, an String containing details about the actions is sent to the server. The server reads the command and makes appropriate changes to the [[instance of GameBoard|GameBoard Class]] or the clients [[Player object.| Player Class]]
Changes are then sent to all clients using the [[Message class object|Message Class]].

## doInfection
Calls the drawInfection method in the [[GameBoard object|GameBoard Class]] a number of times based on the value of the getInfectionRate method in the[[ infectionMarker object|InfectionMarker Class]].

##sendMessageToOtherClients
This method runs through a for loop and sends the same instance of the message class to each client. This is done to insure that all clients have the most up to date information on the [[GameBoard object|GameBoard Class]]

##disconnectSocket
Will remove the socket from the array of sockets in the [[GameServer Class|GameServer Class]].

[[Click here to return to the home page.|Home]]