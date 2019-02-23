The initial proposal was to develop an implementation of the __MiniMax algorithm with Alpha-Beta pruning__.

In the turn of the player are calculated all the feasible hypotheses of placement of the pieces, both in one piece and put two pieces. All positions orthogonal to the parts are checked if they are free and are within the limits of the board.

If it is a valid position, the value of that board is calculated.

For each of these valid pieces are calculated the values ​of the trays that the enemy can generate, and of these possible movements of the enemy are calculated all the possible movements of the player, in order to obtain the worse movement of the player in relation to the best movement of the enemy to always ensure that the possibility of obtaining an unfavorable board for the player is reduced.

In this research, from the moment that a player's future move is less than the calculated move to another enemy piece, one can stop analyzing this enemy move, which is the implementation of Alpha-Beta pruning.

![example](https://user-images.githubusercontent.com/9451036/53287203-aecc4c00-3770-11e9-879e-0bf5266f4fec.png)