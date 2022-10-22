## Challenges
The biggest challenge we faced was identifying a suitable approach that could be used to create somewhat effective agents, within the given timeframe. We understood that attempting to build some of the more advanced techniques such as Monte-Carlo tree search and alpha-beta pruning would probably not be feasible by the preliminary submission. This influenced us to choose the A\* technique at an early stage, as we had more experience with it.

Other techniques such as training a neural network or writing an agent in a classical planning language such as PDDL were appealing ideas, but we anticipated difficulties in creating these agents due to unfamiliarity. Ultimately, we viewed experimenting with more advanced techniques to be a risk: although there was greater potential, by attempting to develop an agent in a manner we are not familiar with, we understood that our efforts could be in vain, and we could easily end up with poor agent performance and low marks.

## Conclusions and Learning
Through our attempts to refine our agents, we seemed to approach an effectiveness ceiling that searching agents simply cannot breach. None of our agent iterations exceeded a performance of 70%. However, this could also be due to creative limitations.

Through implementing AI search techniques, we deepened our understanding of the methods, as were even able to adjust them to meet our goals (see [uniform cost search](AI-Method-2) algorithm). In doing so, we were able to refine the knowledge that was introduced to us earlier in the semester.

## Future work
* The A\* search algorithm was effective for finding the path between two points. It may be possible to improve it with Pacman-specific heuristics.
* Uniform cost search could be replaced with an A\* method that searches for multiple points at once, reducing unnecessary backwards expansion.
* We seemed to reach an effectiveness ceiling for our searching approach. Alternative methods may be required to exceed this ceiling. Adversarial search could be explored, such as Monte-Carlo tree search, or alpha-beta pruning.
* A planning language could be used. This was approach was not investigated in-depth.