# JUSTIFICATION — which route, and why

## 1. What was held identical

I implemented the Bellman backup for value iteration and the action-selection and Q-update functions for Q-learning. The order-up-to sweep and the main simulation environment were supplied in the notebook. The shop model, scoring functions, and comparison code were also supplied.

Both checks passed: `check_bellman_backup` reported that all three tests passed, and `check_q_learning` reported that all tests passed. These checks verify that my functions follow the expected mathematical and implementation rules for the supplied test cases. They do not prove that the strategies are best for every possible shop or that the results generalise to real businesses.

All routes used the same Lecture 11.1 shop: capacity 10, selling price 500 tenge, unit cost 300 tenge, holding cost 40 tenge, shortage cost 100 tenge, starting stock 5, and mean demand 2.48 units per day. The discount factor was γ = 0.95. The scoring rule was the discounted return in the endless shop.

The same seeds, 0 through 9, were used for the routes that involve randomness. The baseline comparison used 30 episodes for the order-up-to sweep and 100,000 environment steps for each Q-learning run. Value iteration used the known transition model and did not need days of shop experience.

The routes did not use the same amount or type of computation. The sweep used 33,000 environment steps, value iteration performed 25,476 state-action backups, and Q-learning used 100,000 environment steps and 100,000 backups. Value iteration was deterministic in this experiment, so it produced one result rather than ten independent seed runs.

## 2. Why each route behaves as it does

The order-up-to sweep is based on evaluating a limited set of candidate policies through simulation. It tries different target stock levels and selects the best-performing one. In the lecture shop, the sweep selected level 4 and achieved the same score as value iteration. This was expected because the optimal policy for that shop is an order-up-to policy.

However, the sweep can only select from the policies it tests. When a delivery fee of 400 tenge was added, the sweep still selected level 4. Its score fell to 1,704.2 tenge, while value iteration found a policy that orders up to 7 when stock is 1 or less. The sweep's restricted policy class could not represent this more flexible decision rule.

Value iteration is based on the Bellman optimality principle. It repeatedly calculates the value of each state using the immediate reward and the discounted value of future states. Because it knows the transition model, it can evaluate actions without collecting real shop experience. In the lecture shop, it found the same order-up-to-4 policy as the sweep. With a delivery fee of 400 tenge, it found a different policy that avoids ordering too frequently.

Value iteration is not directly usable when the transition probabilities and rewards are unknown. In that situation, a manager would first need to estimate the model, or choose a model-free method.

Q-learning is based on temporal-difference learning. It updates action values from observed rewards and the estimated value of the next state. It does not require a transition table. In my runs, Q-learning approached the value-iteration result: its mean regret was 39.2 tenge in the lecture shop and 31.8 tenge in the shop with a 400-tenge delivery fee.

The results support the expectation that Q-learning can learn a good policy from experience, but it does not guarantee that every run will find the optimum within a fixed number of days. It also requires exploration, and its performance depends on the learning rate, exploration rate, and training budget. If the shop changes substantially while the agent is learning, the learned values may no longer describe the current shop.

## 3. What was measured

The comparisons used the same discounted-return scoring rule, γ = 0.95, and seeds 0 through 9 for the stochastic routes. Q-learning used 100,000 steps, with the step-size rule α / (1 + n / half-life), initial α = 0.5, half-life = 50, and ε = 0.2. The order-up-to sweep used 30 episodes in the main comparisons.

In the lecture shop, value iteration and the order-up-to sweep both achieved a mean score of 8,460.2 tenge and zero regret. The sweep's standard deviation across seeds was 0.0. Q-learning achieved a mean score of 8,421.0 tenge, with a standard deviation of 41.5 and a mean regret of 39.2 tenge. Its scores ranged from 8,341.5 to 8,460.2 tenge.

I chose a delivery fee of 400 tenge because the fee table showed a clear difference between the restricted order-up-to policies and the value-iteration optimum. At this fee, the best order-up-to policy scored 1,704.2 tenge, while value iteration scored 4,568.7 tenge. The regret of the best order-up-to policy was therefore 2,864.5 tenge. This made the fee a useful test of whether the routes could handle a shop where ordering decisions depend more strongly on the current stock level.

In the shop with a 400-tenge delivery fee, value iteration achieved 4,568.7 tenge and zero regret. Q-learning achieved a mean score of 4,536.9 tenge, with a standard deviation of 31.2, and mean regret of 31.8 tenge. Its scores ranged from 4,467.1 to 4,568.7 tenge. The order-up-to sweep achieved 1,704.2 tenge, with zero standard deviation and mean regret of 2,864.5 tenge.

I compared regret rather than score because regret measures how far a route is from the value-iteration optimum under the same shop conditions. The raw scores of the two shops are not directly comparable because the delivery fee changes the reward structure. Regret gives a clearer measure of the quality of each route's decisions within its own shop.

Using the same seeds reduces the effect of different random experiences when comparing Q-learning runs. It makes the comparison more meaningful, although it does not remove all uncertainty from the learning process.

## 4. The choice, and what would reverse it

For a manager who knows the shop's transition table and reward structure, I recommend value iteration. In the 400-tenge delivery-fee shop, it achieved zero regret and found a policy that the order-up-to sweep could not represent. It also required no environment days and completed 24,354 state-action backups.

Q-learning is the alternative I would recommend to a manager who does not know the transition table but can collect shop experience. At 100,000 days, its mean regret was 31.8 tenge, compared with 2,864.5 tenge for the sweep. This is a much smaller loss than the sweep's loss, but Q-learning's result varies across seeds and it requires experience.

The budget experiment also supports Q-learning when the manager has limited experience days. At a budget of 1,000 days, Q-learning's mean regret was 408.8, while the sweep's mean regret was 2,940.3. However, the sweep actually used 2,200 days because the notebook requires at least two episodes. Therefore, this is not a perfectly equal-budget comparison at 1,000 days. At 3,000 days, Q-learning's mean regret was 110.4 and the sweep's was 2,940.3; the sweep used 2,200 days. At 10,000 days, Q-learning's mean regret was 144.2 and the sweep's was 2,889.6. At 30,000 days, the values were 30.8 and 2,864.5, respectively. At 100,000 days, they were 31.8 and 2,864.5.

I would choose the sweep only when the manager wants a simple policy from a restricted set of order-up-to rules, or when that policy class is already known to be suitable. I would choose value iteration when the model is available and accurate. I would choose Q-learning when the model is unknown and the manager can afford to gather enough experience.

The recommendation could change if the model were unreliable, the shop's demand or costs changed frequently, or the manager had very little time for learning. A model-based route depends on the quality of the transition table. A learning route depends on the amount and quality of experience and the learner's settings.

## 5. What this comparison cannot settle

This experiment used one shop model, one discount factor, one delivery-fee setting for the main comparison, and ten seeds for the stochastic routes. It does not show that the same ranking will hold for every shop, demand pattern, capacity, or cost structure.

I did not vary the Q-learning step-size schedule or exploration rate in this comparison. The results therefore do not show whether another learning rate or ε would improve Q-learning. The experiment also does not measure the cost of building and maintaining a transition model in a real business.

The Q-learning differences between the mean score and the optimum are relatively small compared with the spread across seeds in both shops. In the lecture shop, mean regret was 39.2 tenge while the standard deviation of the Q-learning score was 41.5. With the delivery fee, mean regret was 31.8 tenge and the score standard deviation was 31.2. This means the exact ranking between value iteration and Q-learning should be treated cautiously, especially when their scores are close.

The sweep's large regret in the fee shop is more substantial than the variation across Q-learning seeds. Still, the conclusion is limited to this particular fee and shop model.

To make the comparison more reliable, I would test more shop configurations, vary the delivery fee and demand distribution, run more seeds, and test different Q-learning step sizes and exploration rates. I would also compare the routes under strictly equal experience-day budgets, including the sweep's minimum-episode requirement. These limitations mean that value iteration is the best choice for the known model in this experiment, not necessarily the best route for every real shop.

## 6. AI-use declaration

I used ChatGPT to help me understand the assignment instructions,  and explain the computational principles behind the three routes. I also used it to help draft and review parts of the Python implementation. I also used for translated texts.                     

I ran the notebook and used its printed outputs and `results.json` to report the measurements. I checked the function tests and used the notebook results to compare the routes. The final choice and interpretation should be based on the results produced by my own notebook run.

 I am responsible for checking the implementation, understanding the functions, and ensuring that the submitted work follows the course's AI-use policy.
