* Formulate IRL as a GAN problem: AIRL
* To get an action in s(state) and in p(stochastic policy 𝛑):learn a reward function f
* GAN's generator: policy 𝛑 (trained by forward RL)
* GAN's discriminator: Dθ(s,a)=exp(f) /[exp(f)+𝛑]

*Policy network
*Reward network
# IRL Compute a MaxEnt reward function from demonstration trajectories.
[Reference](https://www.cs.utexas.edu/~sniekum/classes/RL-F17/desc.php)

MDP = {S, A, θ, γ, R}
> γ ∈ [0, 1) is a discount factor

> The optimal policy π∗ is the policy that maximizes the expected discounted sum of rewards E [􏰀∞t=0 γtR(st, at)|π∗, θ]: 

> State Spacing
  * Discrete
   
> Action:

![](https://github.com/Remosy/DropTheGame/blob/master/img/action.png)
Fire, None

> θsas′ is the probability of a transition from s ∈ S to s′ ∈ S under action a ∈ A:
  * SxAxS matrix

> R(s, a) is a reward function: 
  * S x A matrix
  * policy in which each entry is the probability of taking action a in state s

> State Feature:
  * SxF matrix; F:weight of current reward function

> demos: a list of lists containing D demos of varying lengths
  * [ [D1],[D2],...[Dn] ]; Di:series of states 

> seed weights
  *  a size F array of starting reward weights (Random)

> n epochs: how many times (int) to perform gradient descent steps

> horizon: the finite time horizon (int) of the problem for calculating state frequencies

> learning rate: a multiplicative factor (float) that determines gradient step size
