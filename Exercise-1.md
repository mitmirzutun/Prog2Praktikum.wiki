# Class Connect4
# Class Connect4_alt
/src/aufg1/Connect4_alt.java
## Class variables
_pos_ - __private char__[8][8], uninitialized  
_pos_ saves the data of the already placed tokens on the bord of the current game. _pos_ has following line and column assignment: _pos_[line][column]

_empty_ - __private char__, initialized with '.'  
Placeholder for unset spaces on the bord

_player1_,_player2_ - __private char__,initialized  
_player1_ and _player2_ are the token representations for that player. Player 1 has token 'O' and Player 2 has token 'X'

_player1Turn_ - __private boolean__, initialized with true  
Denotes that it's the turn of player 1

_gameEnded_ - __private boolean__, initialized with false  
Denotes if the game has already ended. It ends when one player wins or no token can be placed anymore
##Constructor
Default Java constructor
##Functions
_start()_ throws Exception - __public void__  
Initializes the game and starts it. Needs to be called separately from the constructor

_game()_ throws Exception - __public void__  
Reads the console input and checks if Input is valid.  
_Valid Input_  
q or Q - quits the running game  
Numbers 1 through 8 - throws a token into the respective column (of 8) of the player whose turn currently is

_display()_ - __private void__  
draws the game bord onto the console with enumeration of the columns above and below

_toString()_ -  __public String__  
returns the String representation of the game

_winner()_ - __private String__  
returns the Winner or if it's a tie