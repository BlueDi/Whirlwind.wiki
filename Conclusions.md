When implementing a digital board game, it is necessary to decide the value of the movements, to calculate the heuristics. This decision will affect the choice of a given movement over another, and as such we may not have represented the original author's view of the game, nor have we chosen the best methods to evaluate that choice.

The solution used for the end of the game may be too heavy. Therefore, looking for a way to determine the end of the game in a simpler way, perhaps using an array of pieces that are defining a chain with good chances of winning, will improve the performance of the program.

The heuristics developed proved to be _inefficient_.

## Improvements

At the level of the __gameplay__, in the future, one could implement the placement of __two pieces per turn__ that is one of the possibilities of the real board game.

At the level of the __algorithms__, one could __compare with other algorithms__ and improve the efficiency of the algorithm. It would also be possible to create more complex heuristics.

At the level of the __analysis__, one could compare __different depths__ of the Mini-Max algorithm.