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

Since our offensive agent is using a blend of two different types of search techniques being [A* Search](AI-Method-1) and [Uniform Cost Search](AI-Method-2), one of the design choices that we made was to treat ghosts as walls. This makes sure that the agent doesn't path towards any ghosts and the ultimate reason for this choice was so that it would reduce the likelihood of getting eaten by an enemy ghost. Furthermore, we only took into account ghosts that weren't scared since eating scared ghosts would allow our agent to eat it which would then make it reset back to its start position possibly giving the agent more time to eat the enemies food.

Although our offensive agent's operation is centred around eating food, we also implemented opportunistic eating of adjacent enemy agents. This was implemented by checking if the `Manhattan Distance` of an enemy agent was 1 and if so our offensive agent can eat it to stop our food from being eaten.

When our offensive agent is eating food, we made a decision to have it return and deposit food after a certain point. This was to make sure that it didn't become too greedy and over extend giving the opponent opportunities to eat our agent. So in the offensive agent, a function called `shouldReturn` was implemented. This took into account the current state of the game and return `True` or `False` on whether the agent should return and deposit it's food. A part of the information that was used by this method was the time elapsed since a capsule was eaten by our agent. If this time was less than 20 moves since a capsule was eaten, then the agent would stay eating food. If a capsule wasn't eaten recently then the decision to return was made by looking at the number of food our offensive agent was carrying through the `food_carrying` variable. So we determined whether to return through the following formula. $$FC \geq 0.2 \times (F + FC)$$ 
where `FC` is equal to the number of food the agent is carrying and `F` equal to the number of food that can be eaten. From this equation we can determine whether to return depending on the portion of food carrying with the food available. The value of `0.2` was used as the proportion value after testing and we thought it would be better if it were a lower value so the agent can return more frequently and deposit food than stay and possibly be eaten.

The most important part of our agent is determining where to go. So our main focus is on eating food and so that is where the agent aims to go. The first part of this process is creating the `costGrid`. This is a data structure which is an instance of the `Grid` object from `game.py` and employs the [Uniform Cost Search](AI-Method-2) technique to get a general cost from the agents position to each food in the opposing teams side. From their the `deadEndMap` object which maps the distances from a dead end where an agent can't escape from if cornered by an enemy to entry of that dead end. We used this knowledge of the distances from an opening to a dead end and the positions of enemy agents to judge whether to go into possible dead ends to eat food. So when picking for food to go to and if it is a dead end, if the agent can go into the dead end and come out before the enemy can get to it, then that food position in the dead end is chosen. This design choice leverages the `deadEndMap` so that we only go into dead ends if it is safe else they are ignored and another point is chosen. If the closest food point is not in a dead end or if the closest food point in a dead end is safe to go to then the agent will path to it by using our AI technique of [A* Search](AI-Method-1). This design choice of choosing food and using the two AI techniques allow the agent to eat food safely and deposit food in a way which minimises risk for the agent to be eaten and potentially losing all the food it has collected.	


## Defensive Agent

## Communication Class

## Other Design Choices
