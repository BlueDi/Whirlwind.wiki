## Random vs. `Heur()`
We noticed that Random beats `Heur()`.

Unlike expected, the created simple heuristics were __not enough to win__ the random plays. 

Since heuristics are based on the number of pieces in the row/column, the `Heur()` move will always be on the same line or adjacent, that Random's move may already have placed a piece, thus preventing _Heur_ to join its sides.

The solution would be to have heuristics that better assess the state of the line.

## `Heur(easy)` vs. `Heur(easy)` & `Heur(hard)` vs. `Heur(hard)`
Contrary to what we expected, players do not have a 50% chance of winning.

The result of the experience was __100% wins__ for the player with whom the __first piece was placed__ on the board.

## `Heur(easy)` vs. `Heur(medium)` & `Heur(medium)` vs. `Heur(hard)` & `Heur(easy)` vs. `Heur(hard)`
As expected: `Heur(medium)` wins `Heur(easy)`, and `Heur(hard)` wins `Heur(easy)` and `Heur(medium)`.

The heuristics created were efficient in obtaining a __better response__.

![results](https://user-images.githubusercontent.com/9451036/53287083-4df04400-376f-11e9-9784-b07066244086.png)