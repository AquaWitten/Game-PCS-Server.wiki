This is the main class where the program is executed from. It instantiates the [[Gameboard|GameBoard Class]] and creates new threads of the [[ClientConnection class|ClientConnection Class]] when a new client connects to the server.

#Methods
Methods that are contained in the class are described here

##inLobby
During the lobby phase of the game, this method will handle new connections from clients, to a maximum of 4 clients.
For each client connection a new thread is created of the class [[ClientConnection|ClientConnection Class]].
When 4 players have connected will wait until all have pressed ready and someone has pressed the start button, this will set the aniSend variable, in [[Lobby Status class|LobbyStatus Class]] to be true and the program will exit the inLobby method.

##gameRunning
Main task is to change the isTurn variable in the [[Player class|Player Class]], to control which player is the active one.
Will exit this method when the game is either won or lost.

##instantiateRoleCards
Will create four instances of the class [[RoleCard|RoleCard Class]] and add it to the roles arraylist.

[[Click here to return to the home page.|Home]]