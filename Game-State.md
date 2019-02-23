The __game state__ can be analyzed in the __Game class__. In this class are present all the logic functions behind the program and a variable with the current player.

The __state of the game__ is stored in the __Board class__, where the object `Piece[][]` represents a _square matrix_ and holds _all possible positions in the board_. 
Each position has a Piece class object that says if there is a player in that position and if so who is the player.