# DECOMPOSITION — Three routes to a better shop

## 1. The subproblems

I divide the task into six subproblems.

**1. Define the shop environment**

This part describes the shop, its inventory, demand, costs, rewards and possible actions. It provides the common environment in which all three routes make decisions.

**2. Find an ordering policy using the order-up-to sweep**

This part evaluates different order-up-to levels by simulating the shop. It returns the best ordering level and the policy based on that level.

**3. Find an ordering policy using value iteration**

This part uses the transition model and reward information to calculate the value of each state and action. It returns a policy that maximizes the expected discounted return according to the model.

**4. Find an ordering policy using Q-learning**

This part learns action values from experience in the shop. It uses exploration and updates its estimates after receiving rewards, then returns a learned ordering policy.

**5. Evaluate and compare the policies**

This part evaluates all three policies using the same scoring rule, discount factor and random seeds. It also compares the policies after changing the delivery fee and when the routes receive the same number of days.

**6. Interpret the results and make a recommendation**

This part uses the experimental results and the principles of the three methods to recommend a route for a shop manager. It also explains limitations and conditions that could change the recommendation.

The subproblems have separate responsibilities. The environment defines the shop, the three policy methods produce decisions, and the evaluation part measures their performance. The recommendation uses the evaluation results rather than implementing another policy.

The decomposition is complete because it covers the environment, all three required routes, their evaluation under the required conditions, and the written conclusion. The policy methods do not overlap in how they obtain a policy: the order-up-to sweep uses simulation, value iteration uses a transition model, and Q-learning uses experience.

A smaller split into only two parts, algorithms and evaluation, would be possible, but it would hide the different inputs and learning principles of the three routes. Keeping them separate makes their boundaries and requirements easier to check.

## 2. Inputs, outputs and data flow

**1. Shop environment**

Inputs: shop parameters, inventory state, demand information, available actions and cost parameters.

Outputs: state and action information, rewards, and the shop's transition information required by the methods and evaluation.

Constraints: the environment must be the same for all routes except when the delivery fee is intentionally changed.

**2. Order-up-to sweep**

Inputs: shop environment, candidate order-up-to levels, simulation settings and random seeds.

Outputs: simulated scores for candidate levels and the selected ordering policy.

The output is a policy that can be passed to the common evaluation procedure.

**3. Value iteration**

Inputs: transition probabilities, reward information, state and action definitions, and discount factor gamma.

Outputs: state values, action values and a policy.

The transition model and reward information must be compatible with the shop environment. If the algorithm does not converge within its allowed stopping conditions, the result should be treated as incomplete rather than automatically accepted.

**4. Q-learning**

Inputs: shop environment, learning rate, exploration settings, discount factor gamma, initial Q-values and number of training days.

Outputs: learned Q-values and a policy that selects actions using those values.

The method must choose only actions allowed by the shop. If the learned values are not usable or training is insufficient, the policy should not be considered reliable without evaluation.

**5. Evaluation and comparison**

Inputs: the three policies, common shop environment, scoring rule, discount factor, ten random seeds and the required experimental conditions.

Outputs: scores, regret and comparison results for each route.

The evaluation must use the same scoring conditions for all routes. The delivery-fee experiment changes only the selected delivery-fee condition. The equal-days experiment compares the routes using the same amount of experience.

**6. Recommendation**

Inputs: evaluation results, algorithm principles, changed-condition results and limitations.

Outputs: a written recommendation, the type of manager or shop for which it is suitable, and conditions that could reverse the choice.

The data flow is:

1. Define the shop environment and its parameters.
2. Use the environment to obtain a policy from the order-up-to sweep.
3. Use the transition model and rewards to obtain a policy from value iteration.
4. Use experience in the environment to obtain a policy from Q-learning.
5. Pass all three policies to the common evaluation procedure.
6. Repeat the comparison after changing the delivery fee and under equal-days conditions.
7. Use the measured results to write the recommendation.

Each policy method can be implemented independently if its inputs and interface are specified. The evaluation procedure does not need to know how a policy was obtained; it only needs a valid policy that can select allowed actions.

## 3. Constraints, assumptions and the reason for the split

The main constraint is that all three routes must be compared under one scoring rule, the same discount factor and the same ten seeds. The shop and scoring system are supplied, so the task is to implement and compare the methods rather than invent a new shop.

The order-up-to sweep may use simulation but does not require the transition table. Value iteration requires the transition table and reward information. Q-learning must learn from experience and should not use the transition table as its learning input.

The delivery-fee experiment changes one condition while keeping the other comparison conditions consistent. The equal-days experiment is necessary because the routes may require different amounts of computation or experience.

I assume that the supplied shop environment is a valid model of the synthetic shop and that the scoring rule measures the objective required by the assignment. I also assume that the random seeds make the experiments reproducible and that the policies use the same state and action definitions.

The assumption that the synthetic shop and its reward model represent the decision problem correctly is the most important. If the model or scoring rule does not reflect the real manager's priorities, the best measured policy may not be the best real-world decision.

An alternative decomposition would be to divide the task into three large parts, one for each route, and place evaluation inside each route. I rejected this split because each route could then use different evaluation settings, making the comparison less fair and harder to verify. A separate evaluation subproblem ensures that all policies are judged by the same rule.

The conclusion is limited to the supplied synthetic shop, selected delivery fee, discount factor, seeds and training budgets. The experiment cannot prove that the same route will be best for every real shop or every demand pattern.
