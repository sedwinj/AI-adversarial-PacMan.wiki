# Design Choices

## Overview

Both agents use the same `ParentAgentInterface` model, which determines which role an agent is in. An agent's role determines whether it acts according to the `OffensiveSearchAgent` or `DefensiveSearchAgent` submodel. Both submodels incorporate AI techniques that were implemented to allow the offensive and defensive agents to be realised. A communication class was utilized to allow both agents to communicate to share information, statuses, and observations.

There were also several design decisions that were implemented but later reworked or removed. There were also design choices that were considered but never implemented, either due to time constraints, or an expectation that they would not provide meaningful benefits to the agents.

## Parent Agent Interface
Each of our agents is a `ParentAgentInterface` object, which contains an `OffensiveSearchAgent` and a `DefensiveSearchAgent`. While these submodels are responsible for determining how an agent will behave after assigning itself (or being assigned) a role, the `ParentAgentInterface` itself is responsible for determining which role the agent is currently assigned. Utilizing the `CommClass`, an agent can update its role using not only it's own information, but also information that its teammate recorded during its previous move.

While the game begins with one agent in offensive mode (returning instructions from its `OffensiveSearchAgent`) and one agent in defensive mode (returning instructions from its `DefensiveSearchAgent`), the mode of these agents throughout the game can switch, or even overlap.

For instance, if the offensive agent dies, provided the defensive agent is not actively pursuing an invader, the roles of the two agents will swap. In doing so, offensive pressure can be maintained through most of the game, since an agent that has not just died will always be much closer to the opponent's side of the playing field than an agent that has just respawned.

![The red Pacman dies, so the orange pacman becomes offensive](gifs/3.gif)
*The red agent dies, causing the orange agent to become offensive in its place. This is an example of role switching.*

Additionally, once a significant advantage has been gained (specifically, our team has a point lead equivalent to 45% of the initial food our team can eat), both agents will switch to a defensive role. This strengthens our team's defenses, making it more difficult for an invader to eat food and then return it. If this advantage is lost, whichever agent is is furthest from the closest invader it is pursuing (if both are pursuing), or is not pursuing an invader (if only one is pursing), or is closer to edible food (if neither are pursuing), will become offensive.

Roles are updated every time the game calls the `chooseAction()` method on a `ParentAgentInterface`. This allows the appropriate submodel to be chosen when determining which action to perform. The above role-updating processes have been extracted to the `updateRole()` method.

## Communication Class

Although the agents in the system can be either offensive or defensive as explained above, they aren't always one or the other. At the start of the game, one is offensive and the other is defensive, but as explained, the agents may need to adopt a different configuration as the game progresses. This is where the `CommClass` comes in.

`CommClass` is a singleton class that provides access to a dictionary of dictionaries, in which each agent can store information that can be accessed or updated by the other agent for or as a result of decision-making purposes. Each agent stores the following information in its dictionary:

- **`isOffensive`:** `True` if the agent has an offensive role; `False` if the agent has a defensive role
- **`agent`:** a reference to the agent
- **`gameState`:** a reference to the latest game state the agent received
- **`pos`:** the last known position of the agent.
- **`pursuing`:** `True` if the agent is pursuing an invader; `False` otherwise

There is an additional metadata dictionary that is treated as read-only after its initialization. This contains useful information about the game that never changes.

## Offensive Submodel

The aim of the offensive submodel is to:

* Eat food from the enemy's side of the board
* Eventually return to its side of the board to deposit food
* Avoid being eaten by enemy ghosts while doing the above

This is accomplished by utilizing a [uniform cost search](AI-Method-2) algorithm to identify the closest food pellets and navigate them, and then using an [A\* search](AI-Method-1) to return to a position on the allied side of the board. Since these search methods were being employed, a method to avoid ghosts was required. The eventual solution was to treat ghosts as walls to avoid pathing directly into them. However, ghosts that were scared were not treated as walls, as they pose no threat to a Pacman.

During it's execution, the offensive agent utilizes a `shouldReturn()` method to determine when it should return to its own territory to deposit the food it currently holds. This method evaluates the current state of the game and returns a boolean value. To avoid being killed while holding a lot of undeposited food, thus wasting the time used to collect this food, the `shouldReturn()` method uses a carrying threshold that, if exceeded, instructs the agent to return to its territory (via pathing to the closest (manhattan distance) food on its side of the board). We determined a value of 20% of the food at the start of the incursion to be a suitable threshold for returning — higher values provided a risk of wasting large amounts of time if eaten, while lower values resulted in poor collection efficiency as the agent would spend a significant amount of its time depositing small amounts of food.

Mathematically the agent will return to its territory to deposit when the following statement is true:
$$ food\_carrying \geq 0.2 \times (food\_remaining + food\_carrying) $$

The exception to this rule is when a power capsule has recently been eaten. When this occurs, the above return rule will be ignored for the agent's next 20 turns, to take advantage of the time that the ghosts are scared. The agent does not take advantage of the full 40-turn scare timer, to avoid being ambushed by trailing ghosts that have suddenly become a threat again.

The most important part of the agent is identifying the best food to path to, and then pathing to it. This process begins with creating a `costGrid`, so that information about the position of each food pellet can be determined. (See the [uniform cost search algorithm](AI-Method-2) for more information.) Using this information, the list of available food is sorted in ascending distance from the agent. Each position in that list is then checked against a `deadEndMap`. If the food is in a dead end path, and if there is an enemy ghost close enough to corner and kill the agent if it navigates to the food, that food is discarded and the next-closest food is considered.

We use knowledge of the distances from an opening to a dead end and the positions of enemy agents to judge whether to go into possible dead ends to eat food. If a food's distance from the mouth of a dead end is half of the maze distance from the offensive agent to the closest (maze distance) ghost it sees, that food cannot be safely eaten.

Food is safe to eat if the following statement is true:
$$ dist\_pac\_to\_ghost > 2 \times food\_dist\_to\_dead\_end\_mouth $$

This design choice prevents offensive agents from entering a dead end if doing so will result in their death or entrapment, assuming the defensive agent plays perfectly.

If there is a food that can be safely navigated to, `costGridBacktrack()` will be executed to determine the next move the agent should make to reach that food. Otherwise, there is no food that can be safely navigated to, so the the agent will utilize our AI technique of [A\* search](AI-Method-1) to path to the closest food in its own territory and deposit what it currently holds.

Although the offensive agent's operation is centred around eating food, it can also detect and eat adjacent invaders when in its own territory. This can be particularly advantageous at the beginning of a game in several layouts, where offensive agents often pass each other.

With the exception of the amount of food the agent holds and the last time a power pill was activated, no other information is persisted between calls to the offensive agent's `chooseAction()` method. All of the above calculations and evaluations are performed before each of this agent's turns. This prevents the agent from committing to an action, allowing it to responsively react to changes in the environment.

## Defensive Submodel

The aim of the defensive submodel is to:
* Patrol food within its own territory, if not pursuing
* Investigate food disappearances within its own territory, if not pursuing
* Relentlessly pursue and kill invaders that it sees

Compared to the offensive agent, this behavior was much simpler to create. This agent relies only on the [A\* search](AI-Method-1) AI method. Unlike the offensive agent, the defensive agent maintains a persistent target position that is preserved between calls to its `chooseAction()` method.

Before making any evaluations, the defensive agent determines if it can see an enemy agent that has invaded its territory. If so, it enters *pursuit mode*, setting the internal variable `pursing` to `True`.

Next, the agent determines if a food pellet in its territory has gone missing since its last observation. If it has, then it must have been eaten by an invader. If the agent is not in pursuit mode, it updates its target position to be this point.

If the agent is currently at its target position, then no food has disappeared. In this case, it patrols the food in its territory. This is accomplished by selecting a random food pellet in its territory and setting this as its target position. Since the target position is also updated whenever an invader is spotted, reaching the target position means that no invader has been spotted, or the located invader has been killed — in either case, the agent exits pursuit mode.

Alternatively, if the agent is in pursuit mode and can see an invader, its target position is updated to the position of the closest invader.

Ultimately, the agent will use the [A\* search method](AI-Method-1) to identify the next action to take to bring it closer to its target position.

These actions culminate in three additional emergent behaviors:
1. The defensive agent will path to the nearest invader it sees. If it looses sight of the invader, it will path to where it was previously seen in an attempt to continue pursuing it.
2. As the defensive agent kills invaders, food will collect where invaders die. Since the agent randomly selects food in its territory when patrolling, it will naturally favor patrolling large clumps of food in its territory.
3. The defensive agent will attempt to be eaten when it is scared, which makes it become a threat sooner. This behavior is most effective on smaller maps.

## Other Design Choices

Below will detail several design choices that were reconsidered and removed, considered by could not be implemented due to time constraints, or were considered and then rejected after internal discussion.

### Removed Implemented Design Choices

The most significant removed element is the `spooked` attribute for the offensive agent. Initially, this was a boolean variable which would make the offensive agent path home (and then reset) immediately whenever it saw an enemy ghost. This was a temporary band-aid fix to reduce the frequency of the offensive agent being killed while carrying large amounts of food. A common issue at the time was that the offensive agent would path into dead ends that it could not safely escape from. Notably, agents that were not carrying any food could not be spooked.

This feature was later removed with the introduction of a more optimal decision tree that consults a dead end map. Mapping the dead end paths of a playing field provided a metric for determining whether a food pellet could be safely collected, considering the distance of the pellet from the mouth of the dead end it is in, as well as the distance of the offensive agent from an enemy ghost. This superior method allowed the offensive agent to determine which food it could and could not eat safely, thus choosing to disregard the food that could not be eaten safely.

Another feature that was implemented but later removed was treating cells adjacent to enemy ghosts as walls. This feature was present in earlier iterations of our offensive agent, but was later accidentally removed. This is unfortunate, because it made our offensive agent play more cautiously, resulting in it dying less.

### More Possible Design Choices

The dead end map only considers dead end paths with a width of one cell. This is a known issue that, on some layouts, leads to the offensive agent entering dead ends that are 2- or 3-cells wide, and dying because of this. If more time was available, perhaps a solution to this issue could have been designed.

Currently, cells are marked as being in a dead end path if all but one of their adjacent cells is a wall or a in a dead end path. How deep each cell is into a dead end path is also recorded.

Another issue that could be explored is how the dead end map is consulted. Currently, an offensive agent will choose to not enter a dead end based on the distance to the closest enemy ghost it can see. This assumes that enemy defenders will perfectly and consistently pursue the offensive agent. However, if this is not the case, then it may be beneficial to change the policy for rejecting food in a dead end: instead, the offensive agent could choose to not enter a dead end based on the maze distance between the mouth of the dead end and the ghost closest to it. This would encourage the agent to path to food in dead ends that it cannot observe, even if a ghost is pursuing it, so that it can eat the food in the event that it has gained distance from its pursuer by the time it reaches the food. Although this change in policy is unlikely to benefit the offensive agent, and may actually harm its performance, this was ultimately untested.
