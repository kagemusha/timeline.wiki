## Normal Flow

### Creating a Game

* Creator choses a name and game code, which POSTed to server games route
* Server returns Game and Player models, and creates the game channel
* Client connects to the game channel

### Joining a Game

* Player choses a name and fills in the game code and POSTs to the players route
* Server returns Game and Player models
* Client connects to the game channel

### Starting the Game

* Creator clicks the Start Game button
* A start-game message gets pushed to the game channel
* Server must:
    * update game status to something like "in progress"
    * order cards to be played
* All players receive game-started message
* Clients must receive channel message telling them the current card and whose turn it is

### Taking a Turn

* Player places a card on the board
* card-placed message sent to server
* server determines if correct or not
* if incorrect, sends incorrect message
* if correct
    - send board-changed message with the new card
    - if current player's card total is zero
        * server changes game status and sends out game-end message
    - if game continues, send out message with new card and whose turn it is


## Exceptional conditions

### Player leaves game



