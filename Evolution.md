# Evolution of the approach

This page explains the revisions that each of the agents went through.
Each approach consists of several commits to properly implement the feature.

## Offensive Agent

### First Approach - Alpha-Beta Pruning

Out first approach was to use Alpha-Beta Pruning to find the best path for the pacmen to move.
To implement this, we used our code from Project 2 and modified it to work with this new project.

However, despite several attempts, there was a bug in the Alpha-Beta Search which resulted in recursion errors.
After some discussion, it was ultimately decided that our time would be better spent implementing a different algorithm.
We decided this after realising that Alpha-Beta Pruning would be limited by recursion depth, so even if we fixed all of the errors in the code, we would need to implement another algorithm for path finding anyway.
We ultimately decided that the A\* search would be a far better option for path finding in this project.


### Second Approach - A\* Search

Our second approach was to use an A\* search for path finding.
Using A\* for path finding, we were able to implement our first attempt at the offensive and defensive agents.
For more information on the A\* search click [here](AI-Method-1.md)

Our offensive agent used the following strategy:
- The agent picks closest food and paths to it.
- If places adjacent to the agent contain pellets, the agent will eat them.
- The agent returns home if an enemy ghost is spotted.
- The agent ignores scared enemy ghosts and only eats them incidentally due to its pathing.

This is the agent we submitted for the preliminary competition.
While this agent did perform well in the preliminary competition, there were a few issues that would need to be addressed in the future.
One issue was that the agent would often get eaten by a ghost because it was trapped in a dead end.
Another issue was that due to the agent always returning home whenever a ghost was spotted, it would get stuck on the border - going between its home area and the enemy's.

#### Demo
![Offensive A star Gif](gifs/4.gif)

#### Competition results: Position - 8/60 | Percentile - 60%
![Approach2](images/prelim_results.png)

#### Strategy Summary
This approach for the offensive agent worked quite well and was able to place 8th in the preliminary submission.
This agent was initially intended to be a temporary solution, however due to its initial performance, we continued to use it for the duration of the project, albeit with modifications.

### Third Approach - Dead End Map

Our next approach was to implement an algorithm, which could recognise a dead end.
The motivation for this algorithm was to avoid a circumstance where the offensive agent enters a dead end and an enemy ghost traps it.
We define a dead end as an enclosed space where 3/4 adjacent spaces are walls.
The dead ends are extended if there is only one adjacent space that is not a dead end.

This algorithm was implemented in the function `generateDeadEndMap()` within `map_addendum.py`.
The function takes a *wall grid* as an input and checks every position within the grid to see if it is a dead end or not.
A new grid is returned, which indicates whether each position is a dead end or not.
This new grid was utilised by having the offensive agent avoid entering a dead end if it can see a ghost.

While this method was effective, and helped the agent avoid being eaten, the original intent was to have the agent be able to determine whether or not it could be eaten in the time it would take to eat the food and return from the dead end.
However, due to time constraints, this could never be fully realised and was abandoned.

Another limitation of our implementation is that it cannot recognise a dead end if it is two cells wide.
This was unable to be resolved, due to time constraints.

This approach allowed for a slight improvement to the performance in the testing.
While not a substantial improvement, it still made a big difference in how often the offensive agent was being eaten.

#### Demo
![Dead End Map Gif](gifs/1_2.gif)

#### Competition results: Position - 7/39| Percentile - 64%
![Approach3](images/deadend_results.png)

#### Strategy Summary
This approach helped the offensive agent avoid being stuck within dead ends, resulting in fewer deaths for our offensive agent.
And despite being unable to implement the feature fully, it still helped the performance of the agent.

### Fourth Approach - Uniform Cost Search

Our third approach was to use a uniform cost search to identify the costs of movement to any of the target food on the map.
The algorithm is implemented in the function `uniformCostSearch()` within the file `pacmanSearch.py`.
The function takes the inputs *wallGrid*, a starting position, and a list of all of the target food.
After performing the search, *costGrid* is returned.
Positions within *costGrid* can have one of several values:
- (cost, ancestorDirection) tuple, if the path to that position has been calculated
- -1 if the position is a wall
- None otherwise
For more information on the Uniform Cost Search, click [here](AI-Method-2.md)

We then updated our agent to use this to find its target food, by running the function and then going to the food with the lowest cost.
The agent then navigates to the food using A\*.

This algorithm was implemented to help prevent situations where the offensive agent would get stuck going between two adjacent points.
While this approach did not make much difference to the overall performance of the offensive agent, preventing situations where the agent gets stuck would help ensure that games were not lost that could have been won.

Because this algorithm is only used for internal logic, it cannot be demoed as a gif.

#### Competition results: Position - 8/45| Percentile - 64%
![Approach4](images/uniform_results.png)

#### Strategy Summary
This algorithm accomplished its purpose of preventing the agent from getting stuck.
However, this did not seemingly affect the performance of the agent.

## Defensive Agent

### First Approach - A\* Search

Our initial approach for path finding in the defensive agent was to use A\*.
For more information on the A\* search click [here](AI-Method-1.md)

Our defensive agent was implemented using the following strategy:
- In normal circumstances, the agent picks random defending food and paths to it.
- Once the target is reached it picks a new defending food to path to.
- Whenever defending food disappears, the defending agent heads towards the food to try and find an invader.
- If an enemy pacman is spotted, the agent pursues it.
- If the enemy pacman eats a power pellet, the agent tries to get eaten as soon as possible (this ensures that the agent can go back to defending as soon as possible).

This is the agent we submitted for the preliminary competition.
Upon analysis of the performance of the defensive agent in the preliminary competition, it was ultimately decided that the implementation of the defensive agent would only need slight modification.
The agent performed extremely well and was able to always properly deal with invading pacmen.

#### Demo
![Defensive Gif](gifs/1_2.gif)

#### Competition results: Position - 8/60 | Percentile - 60%
![Approach2](images/prelim_results.png)

#### Strategy Summary
This approach for the defending agent worked extremely well and was able to place 8th in the preliminary submission.
We could see no way of substantially improving the performance of the defending agent without completely changing our defending strategy.


## Combined Agent
### First Approach - Role Switching

The combined agent was the final stage of our implementation.
The idea was to be able to alter the behaviour of the agents depending on the circumstances of the game.
This was accomplished by creating a parent agent class which could determine whether the agent needed to be offensive or defensive, and then acted as the respective agent.

This agent went through several revisions to decide how and when the agents switch roles.
The final strategy for the role switching implementation is:
- At the beginning of the match one agent is offensive and one is defensive.
- When a lead if obtained, both agents become defensive to try and preserve the lead.
- If the lead is lost, i.e. our team starts losing or is tied, one agent becomes offensive
    - This is determined by if the agents are pursuing an enemy or not and who is closer to the food
- During normal play, if the offensive agent is eaten, the defensive agent becomes offensive
    - This was done to try and minimise the amount of time without an offensive agent
    - The defensive agent does not switch if it is currently pursuing an enemy


There were some ideas for strategy that were discussed but were ultimately abandoned:
- A potential optimisation where the defensive agent becomes offensive while the current offensive agent returns home with the food
    - Was abandoned due to time constraints
- A potential idea where both agents would become offensive if our team was losing by a certain threshold
    - Was abandoned after a discussion where it was decided that this strategy would not make a significant difference

In order to facilitate switching, the agents needed to be able to communicate with each other to allow for strategy.
This was accomplished by implementing a communication class.
This was used to store information about the agents (e.g. position, whether they're offensive, whether they're pursuing an enemy), as well as to store information about the game itself (e.g. the game state and the total amount of food on the map).
Both agents have access to all of the data stored in the communication class.

The performance of this agent in the final submission was a modest improvement over our previous agents.
However, the agent was never able to reach past 70% despite a series of revisions and modifications.
We believe that in order to significantly increase the performance of the agent, there would need to be significant changes to both the offensive and defensive agents.

#### Demo
![Role Switching Gif](gifs/3.gif)

#### Final testing results: Position - 12/54 | Percentile - 68%
![Approach5](images/final_testing_results.png)

#### Strategy Summary
The performance of this agent is a modest increase from the preliminary submission.
Using the same techniques, we could not substantially improve the performance, and it plateaued around 67%.
Complete changes to the agent logic would need to be done to substantially improve the performance.

