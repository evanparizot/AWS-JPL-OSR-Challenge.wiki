### Clipped PPO
**P**roximal **P**olicy **O**ptimization


### [Policy Gradient Methods](https://medium.com/@jonathan_hui/rl-natural-policy-gradient-actor-critic-using-kronecker-factored-trust-region-acktr-58f3798a4a93)
- Popular methods used in reinforcement learning. PG increases the chance of taking actions that have good rewards.
- Suffers from bad sample efficiency and poor convergence
`sample efficiency` measures amount of samples needed to improve a policy. can be expensive.
`convergence` is about whether the policy will converge to an optimal policy

#### Natural Policy Gradient
- Based on _Minorize-Maximization_ algorithm which optimizes a policy for the maximum discounted rewards.
- Basic statement is that want to optimize a lower bound function every iteration until policy converges
- Define an optimization of the lower bound function as a trust region optimization


#### Gradient Descent
- 