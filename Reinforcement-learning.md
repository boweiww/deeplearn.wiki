Reinforcement learning becomes popular recently.

Reinforcement learning is a universal method on solving problems, but not a great method on all problems.
I mean, RL can works good on most problems, but it usually not the best method to solve the problem. 

For the problems that cannot be easily transfer to a simple optimization problem (like linear regression or convex optimization). The RL could works well(like Atari game and go game).

RL may also require a sophisticated reward system. In some complex problems, the agent of the RL may do some Absurd things to get the high reward. Besides, RL can easily get the local minimum in convex optimization problems.

Book recommend about RL: Reinforcement Learning:An Introduction by: Richard S. Sutton and Andrew G. Barto 

Four key objects of RL: a policy, a reward function, a value function, and, optionally, a model of the environment(Sutton).

Basic idea of RL is to remember what is the reward of correspond action. Generally, RL has two methods: exploration and exploitation. Exploration is to find which is the best action, exploitation is to do the best action under the model's view.

Just introduce basic ideas of RL at here:

MDP(Markov Decision Processes):
The basic process is: take action ---> get reward ---> refresh estimate by reward ---> take action

