## Find the Best Implementation for Query
The VolcanoPlanner repeatedly fires rules in a series of phases to reduce the cost. In each phase the exact rules that may be fired varies.
The planner offers two ways to select the implementation within phases:
1. **Non-ambitious mode**: the planner terminates as soon as it has found any implementation, no matter how expensive. (The planner also terminates when there is no rule match in the queue. TODO: is that we will always find an implementation before running out the rule matches?)

2. **Ambitious mode**: the planner keeps applying rules as long as they continue to reduce the cost (with some criteria).

TODO: why the optimization process is divided into phases? Which rules are put in first phases and which rules are put last?

### Ambitious Mode
In the ambitious mode, the planner fires rules exhaustively (TODO is it really exhaustive?) to lower the cost. In order to limit the cost for the optimization process, the planner can be configured impatient, which adds some early termination criteria to prune less useful matches.

#### Impatient planner
TODO