# AI Method 2 - Uniform Cost Search
## Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree
### Motivation
This algorithm was necessitated by a need to determine the maze distance from the offensive agent to every piece of food. While running our A\* search to every food pellet can return identical results, that method does not cache the distance to points that are not food, thus taking longer than a uniform cost search. 

[Back to top](#table-of-contents)

### Application
This algorithm can be located in *pacmanSearch.py*, and is called `uniformCostSearch()`. It accepts a *wall grid*, a starting position, and a *food list*, and returns a grid of tuples containing distance and pathing information. We call this returned object a *cost grid*. Each position in a *cost grid* has 3 types of values:
- `-1`, if the corresponding position in the *wall grid* is a wall.
- a tuple of `(cost, ancestor direction)`, if the the algorithm has expanded the position.
  - `cost` is the distance to the starting position.
  - `ancestor direction` is the direction of the first adjacent node, A, that was expanded to add this node to the frontier. If this node is South of A, then A is North of this node: this `ancestor direction` is North. 
- `None`, if the algorithm has not expanded the position

Unlike a traditional uniform cost search that only determines the distance and path to a particular input point, our algorithm determines this information for all points in the *food list*. This is achieved by storing the ancestor and depth to each visited node in the *cost grid*, and only halting the algorithm once every piece of food in the *food list* has been visited or there are no more positions in the frontier. This can save time when all food can be pathed to, as the algorithm won't explore every position in the maze.

Storing this data in a `Grid` (from *game.py*) allows the path cost for any food to be looked up directly. Following the chain of ancestors returns a path from the food to the offensive agent, the reverse of which can be determined by reversing the order of directions encountered, and inverting each direction. The method `costGridBacktrack()` is provided, which does this.

[Back to top](#table-of-contents)

### Trade-offs

#### *Advantages*
In scenarios where the offensive agent discards a candidate food as a target position to navigate to (i.e. [avoiding dead ends](Evolution#third-approach---dead-end-map)), it will likely discard several more on the same basis. Using a uniform cost search allows this process to be optimized. With A\*, we needed to loop through every food to find the closest that had not been discarded, using a manhattan distance metric to estimate maze distance. With uniform search cost, we can determine the maze distance to all foods simultaneously and with more accurately. Furthermore, we cache information when determining maze distances, which is more time- and space-efficient compared to performing an A\* search on every piece of food.

Furthermore, calculating and storing the distance of all food at once allows the food list to be sorted. This makes identifying the next-closest food to navigate to a much easier process if any food is discarded. Additionally, food that cannot be pathed to due to a ghost blocking it can be completely ignored.

#### *Disadvantages*
Given the provided layouts, and for large sets where each goal position is accessible, it is more efficient to perform a uniform cost search to find all set positions than to perform an A\* search for each set position. However, for smaller sets, or when the target positions are sufficiently far from the starting position, repeated A\* searches are more effective. This is due to the backtracking nature of the uniform cost search, which also expands the search in directions where there are no food.

In scenarios where there are few remaining food pellets, the above inefficiency becomes more relevant. Furthermore, when the closest food is accessible and is not in a dead end, the data for the rest of the food positions is not used, thus their computations were wasted. In fact, it is expected that there will regularly be wasted computations, because discarding food as target positions only occurs under specific circumstances (i.e. [avoiding dead ends](Evolution#third-approach---dead-end-map)).

Despite these inefficiencies existing, they do not significantly impact the performance of our offensive agent when they occur, so the tradeoff was deemed acceptable.

[Back to top](#table-of-contents)

### Future improvements
This algorithm was adopted as a simple solution to determine the maze distance and path to a points in the food list. A more optimal approach that accomplishes the same results could be used in its stead.

We discussed an idea for a modified A\* method that caches paths and maze distances in a similar manner, but abandoned it. Although it would have the benefit of not expanding the search in directions that do not contain food, we believed this approach would be more difficult to design. Since none of our agents had ever timed out, there was no need to unnecessarily optimize acceptable code. However, our current method could still be replaced with this similar, caching A\* method for greater efficiency.

[Back to top](#table-of-contents#)
