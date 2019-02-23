# Game State
The __game state__ can be analyzed in the __Game class__. In this class are present all the logic functions behind the program and a variable with the current player.

The __state of the game__ is stored in the __Board class__, where the object `Piece[][]` represents a _square matrix_ and holds _all possible positions in the board_. 
Each position has a Piece class object that says if there is a player in that position and if so who is the player.

## Transition Function
The transition between game states occurs when a move is made. In the code this is represented by the function `Game.turn()` that invokes the `miniMax()` method where the MiniMax algorithm will be calculated to obtain the play that is then performed when invoking the function `board.setPiece(Piece p)` that places the piece _p_ in the board represented by the _board_ object.

## Evaluation Function
The evaluation function is in the code called by `calcHeur(Heur h)`, which receives an object of the class _Heur_ that contains the position in the tray being evaluated, the movement relative to that position where the piece will be placed, and the value of that movement.