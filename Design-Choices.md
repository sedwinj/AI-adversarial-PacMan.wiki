# Design Choices

## Overview

For a summary of the design choices that were made with our Pacman agents there are a few to point out before explaining them in full detail later on. Out agents are divided into two types which include an `Offensive` and `Defensive` agent. As their name suggests their underlying logic and therefore their actions are completely different to each other. This would include references to the AI Techniques that were implemented to allow our offensive and defensive agents to be realised. Another design choice that will be expanded upon is that we had a communication method to be able to allow both agents to communicate between each other to allow them to alter their behaviour based on the current state of the game.

Other than an explanation of the agent types and the reason behind them, when it comes to design choices there were also other aspects that need to be mentioned. The first is design choices that we initially implemented but then removed for one reason or another and the second is design choices that we weren't able to implement due to factors like time constraints but were promising enough to be considered for implementing in our agents if times was permitting.

## Offensive Agent

The offensive agent is the most complex agent type that we implemented compared to the defensive agent. The main goal of it was obviously to go into the enemies side and eat food and deposit it to our side to gain points however there were many aspects to how this agent goes about doing so which need to be explained.

When the offensive agent is trying to eat food and avoid ghosts we designed it to take into account certain aspects of the current game. So in the `chooseAction` method of the offensive agent stored important information which then allowed the agent to make a decision on which action it took.

- Enemy threats: All ghost agents that our agent could see.
- Food list: All food that the agent is able to eat on the opponents side.
- Defending food list: All food that is on our side.
- Position: The current position of the agent before it makes a move.

Since our offensive agent is using a blend of two different types of search techniques being [A\* Search](AI-Method-1) and [Uniform Cost Search](AI-Method-2), one of the design choices that we made was to treat ghosts as walls. This makes sure that the agent doesn't path towards any ghosts and the ultimate reason for this choice was so that it would reduce the likelihood of getting eaten by an enemy ghost. Furthermore, we only took into account ghosts that weren't scared since eating scared ghosts would allow our agent to eat it which would then make it reset back to its start position possibly giving the agent more time to eat the enemies food.

Although our offensive agent's operation is centred around eating food, we also implemented opportunistic eating of adjacent enemy agents. This was implemented by checking if the `Manhattan Distance` of an enemy agent was 1 and if so our offensive agent can eat it to stop our food from being eaten.

When our offensive agent is eating food, we made a decision to have it return and deposit food after a certain point. This was to make sure that it didn't become too greedy and over extend giving the opponent opportunities to eat our agent. So in the offensive agent, a function called `shouldReturn` was implemented. This took into account the current state of the game and return `True` or `False` on whether the agent should return and deposit it's food. A part of the information that was used by this method was the time elapsed since a capsule was eaten by our agent. If this time was less than 20 moves since a capsule was eaten, then the agent would stay eating food. If a capsule wasn't eaten recently then the decision to return was made by looking at the number of food our offensive agent was carrying through the `food_carrying` variable. So we determined whether to return through the following formula. $$FC \geq 0.2 \times (F + FC)$$
where `FC` is equal to the number of food the agent is carrying and `F` equal to the number of food that can be eaten. From this equation we can determine whether to return depending on the portion of food carrying with the food available. The value of `0.2` was used as the proportion value after testing and we thought it would be better if it were a lower value so the agent can return more frequently and deposit food than stay and possibly be eaten.

The most important part of our agent is determining where to go. So our main focus is on eating food and so that is where the agent aims to go. The first part of this process is creating the `costGrid`. This is a data structure which is an instance of the `Grid` object from `game.py` and employs the [Uniform Cost Search](AI-Method-2) technique to get a general cost from the agents position to each food in the opposing teams side. From their the `deadEndMap` object which maps the distances from a dead end where an agent can't escape from if cornered by an enemy to entry of that dead end. We used this knowledge of the distances from an opening to a dead end and the positions of enemy agents to judge whether to go into possible dead ends to eat food. So when picking for food to go to and if it is a dead end, if the agent can go into the dead end and come out before the enemy can get to it, then that food position in the dead end is chosen. This design choice leverages the `deadEndMap` so that we only go into dead ends if it is safe else they are ignored and another point is chosen. If the closest food point is not in a dead end or if the closest food point in a dead end is safe to go to then the agent will path to it by using our AI technique of [A\* Search](AI-Method-1). This design choice of choosing food and using the two AI techniques allow the agent to eat food safely and deposit food in a way which minimises risk for the agent to be eaten and potentially losing all the food it has collected.

## Defensive Agent

Now that the offensive agent has been discussed, here the defensive agent will be explained. The defensive agent is somewhat simple compared to the offensive agent however there are still a couple of key design choices which made our defensive agent work well and was a key reason to our system getting a good score on the testing server.

The defensive agent needs some information initially from the current state of the game which is in the `chooseAction` method of the defensive agent class. The information needed by the defensive agent when making a decision on what move to make is as follows.

- Enemy Agents: The enemy agents that the defensive agent can see.

When an agent sees an enemy agent or when an enemy is observable by the defensive agent, there is a variable in the defensive class called `pursuing`. This is an important part of the defensive agent class as it determines the agents behaviour when around enemy agents. This design choice was made to allow the agent to determine how to process the current state of the game into determining what move to make.

Another core part of the defensive agent is the `investigateMissingFood` method. The design for this aspect was justified through the idea that if an enemy agent is eating food from our side, we can use get the current list of food that we are defending with the food list from the previous turn through the `getPreviousObservation` method in the infrastructure. From their the food positions for both lists can be examined and any differences between the two indicate that our food is being eaten and so the defensive agent will go to that position. By doing this the defensive agent can go to a position which had a food and will eventually come into contact with an enemy agent from which it can be dealt with. For getting the path to a specific point, the defensive agent uses [A\* Search](AI-Method-1) to find the path to a given point. This design choice of using the previous and current food list to check for eaten food allows the defensive agent to increase it's chance of finding an enemy and protecting its food.

If no food was eaten when comparing the previous and the current turns, then the agent can just patrol the area it is defending. The idea of patrolling is justified since no enemy agents are in the defending area since the food isn't being eaten and instead of being in just one place until food is being eaten, it is better to patrol the area which increases the likelihood of eventually coming into contact with an enemy agent. Patrolling in the defensive agent is simply just picking and going to a random food point that we are defending. This also has an advantage especially later in the game since when an enemy gets eaten the food is scattered where they were eaten and so food will eventually pile up around specific areas instead of being spread out like the start of the game. So when the agent patrols to a random food point that food point will most likely be close to most of the other food points making it easier to detect an enemy agent if it spots one.

For the agent to choose between going to food that is being eaten or attacking an enemy that has been spotted, the decision was made to prioritise enemies that have already been seen which will be denoted by the `pursuing` flag. If it is true then the defensive agent will lock onto the nearest enemy agent that it can see. The `Manhattan Distance` was used to determine the closest enemy agent and that agent was then the target of the defensive agent. The decision to choose eating the agent over going to eaten food was to eliminate threats as soon as possible since they could eat a lot of food if they are left unchecked.

## Communication Class

Although the agents in the system can be either offensive or defensive as explained above, they aren't always one or the other. At the start of the game one is offensive and the other is defensive but as the game goes on the agents may have to adopt a new offensive or defensive strategy. That is where the `CommClass` comes in. This design can be justified by the fact that as the game changes, it might not always be necessary for one agent to be offensive and the other defensive and so this class allows the agents before every turn to choose which agent style they will adopt.

When running the actual game, since the communication class required both agents to have access to it, a new class called `ParentAgentInterface` was created which was the class assigned to each agent when the game is run. This class has access to the communication class as well as an instance of the offensive and defensive agent class. The `_gameData` dictionary in the communication class allows the agents to access data which allows the agents to choose whether to go offensive or defensive. Information that is stored in the dictionary is as follows.

- isOffensive: Boolean variable for whether the agent is offensive or not.
- Agent: A reference to the agent object.
- Game State: Reference to current game state object.
- Position: Current position of the agent.
- Pursuing: Whether the agent is pursuing an enemy agent.
- Meta Data: Includes the number of food that can be eaten and a winning threshold value which is 45% of the number of food available to be eaten at the start of the game.

From the information above that is stored, when the `chooseAction` method is called in the parent interface class, the information is used to determine whether the action for the agent will be offensive or defensively minded. This design of having a communication class is justified as it allows the class to act as a central hub of knowledge which then allows the agents to determine what type of action to take next.

Since the situation of the game may change, the agent strategy also needs to change. This is done in the method `updateRole` in the parent agent interface class. This method ultimately updates the communication class to determine whether the agent will go offensive or defensive. The conditions that are checked for what the agent does are as follows.

- Any offensive agent is switched to defensive whenever the score of the game is greater than our determined winning threshold. So if we are winning considerably then having both agents on defense would mean that it would be harder for the opponents to eat food since there are two agents defending.
- In the case of losing, if both agents are defensive then we need to get food and so the agent which is closest to the enemy area will become offensive. However if an agent is pursuing an enemy, then the agent which is not pursuing becomes offensive.
- If an offensive agent has just been eaten then the defensive agent if not pursuing becomes offensive and the other becomes defensive. This design choice was made since going back from the start to the enemy area takes time and so allowing the defensive agent to become offensive saves time which would result in possibly more food being eaten.

## Other Design Choices

In this section some of the design choices that we implemented but didn't make the final system or things we could have implemented if more time was available will be explained.

### Removed Implemented Design Choices

The main design choice we had but removed was that the offensive agent had a variable called `spooked`. This was a boolean variable which was true if there was an enemy ghost nearby and so it acted scared. The rational behind this design choice at the time was that it would reduce the amount of times the offensive agent would be eaten. However this made the agent go back and forth around a position in the middle of the map when it saw an enemy agent. So therefore this was replaced with the `deadEndMap` as it allowed the agent to go for food while avoiding positions like dead ends. This choice was better as the agent could get food as well as not being eaten instead of just being scared and not going for food at all which decreased our chances of getting food and therefore winning more games.

### More Possible Design Choices

If more time was permitted there was one key design that we could implement or change about the current system. This has to do with the `deadEndMap` and is the way in which the metrics for the distances to dead ends are calculated. The change would be to calculate the distances from the closest ghost agent to the opening of the dead end instead of the dead end to the agent position. This design choice would have allowed the agent to be more accurate in what food it could go for and would deal with instances in which the agent would just stay in its own area since no food point is suitable to go to since the enemy is closer to the food in the dead end than the agent is.

Another change which is substantial that would be implemented is how dead ends are classified. The current system classifies a dead end where the position has three adjacent walls which means only one way out. However on certain layouts, dead end areas may be wider and so the agent isn't smart enough given the current implementation of the `deadEndMap` for choosing when to go into dead end areas or not. So a design choice that we believe would drastically improve our agent is identifying dead ends that are wider than just counting the walls at specific positions which would allow the agent to perform well on different types of layouts.
