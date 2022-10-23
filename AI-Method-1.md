# AI Technique 1 - A\* Search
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
This algorithm was required to allow for both of the agents to be able to find the shortest distance to their target.
By performing this search each turn, it is always assured that each agent is on the shortest path to its target.

[Back to top](#table-of-contents)

### Application  

[Back to top](#table-of-contents)

This algorithm is located in `pacmanSearch.py` and is called `aStarSearch()`.
This search accepts a *wall grid*, a starting position, a goal position, and a boolean variable *returnDirections*.
If *returnDirections* is true, the function returns the path to the target as a list of directions.
Otherwise, the function returns only the direction.

In the final implementation, both agents make use of the A\* search.
After deciding the best food for it to path to, the offensive agent uses A\* to navigate to its target.
The offensive agent also uses A\* to navigate home after it has decided that it has eaten enough food.

The defensive agent uses A\* for all of its pathing.
When the agent is acting normally, it uses A\* to find its way to a random target position.
If the agent is investigating food, after food has disappeared, the A\* search is used with *returnDirections* set to true.
This gives an exact path for the agent to follow towards where the food has disappeared.
The reason we do this is in the circumstance where multiple pellets disappear at once - meaning that there are multiple invading pacmen.
We compare the paths and head towards the closer invader, as there is a better chance of catching the closer invader.

The heuristic function used for our implementation estimates the distance to the goal using the Manhattan distance.


### Trade-offs  

#### *Advantages*  

The main advantage of our A\* implementation is that it is an admissible algorithm.
By using the Manhattan distance to the goal as a heuristic function, it is ensured that the calculated path will be the optimal path to the target (assuming a path exists).
Because A\* will always return the optimal path, it was the clear choice for path finding in our code.

Another advantage to A\* is its efficiency compared to similar path finding algorithms.
There is no other admissible algorithm which can return an optimal path, while generating as few nodes as A\* does.

#### *Disadvantages*

One potential disadvantage to the A\* search is its space complexity - $O(b^d)$.
Despite A\* being more efficient than similar admissible algorithms, it still expands many nodes to find the optimal path.
While this was never an issue in this project, as the competition machines had more than enough memory for the complexity of the pacman game.
The space complexity would need to be taken into account if the game was more complicated or the competition machines were far more memory limited.

Another disadvantage is that the performance of the algorithm is entirely dependent on the quality of the heuristic function.
The heuristic function used in our implementation only works based on the Manhattan distance, so it is admissible.
However, if the heuristic function were to be expanded with more pacman specific criteria, the cost estimation could potentially be inaccurate.
This would cause the algorithm to not be admissible - resulting in sub-optimal performance.

[Back to top](#table-of-contents)

### Future improvements  

[Back to top](#table-of-contents)

If this algorithm were to be improved, it would be done by creating a better heuristic function.
In the final implementation, most of the agent logic is done before the A\* search function is called - as the function is only focused on finding the shortest path to its target.
Instead, the code could be written so that some of this logic is instead done within the heuristic function.


