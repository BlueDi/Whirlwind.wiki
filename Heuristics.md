To evaluate the trajectory we follow the expression: `2*A - B + C + D`, the meanings of the variables being:
* __A__ - Number of player's pieces in the line where the piece will be placed;
* __B__ - Number of enemies in the line/column where the piece will be placed, give up if it is already difficult to follow that path;
* __C__ - Number of enemies in position line/column to prevent the enemy from winning.
* __D__ - Number of pieces in the rows/columns adjacent to the position you are checking because you can also win by the diagonals.

In these evaluations, in the case of the player of the white pieces the lines analyzed are horizontal and for the player of the Black pieces, the lines analyzed are vertical.

There are various heuristics implemented.
* When in the wiki `heur(easy)` is referred, the expression is `2*A`;
* When `heur(medium)` is referred is `2*A - B + C`;
* When `heur(hard)` is referred is `2*A - B + C + D`.