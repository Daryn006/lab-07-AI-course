# How I split the shop task

## 1. The subproblems

The manager needs a rule for one question each morning: how much stock should the shop order? I split the work into four parts.

1. Set up the shop. This part says what can happen in one day and how much money the shop makes.
2. Find a rule. The sweep tries shelf levels. Value iteration uses the shop tables. Q-learning learns from days in the shop. Each method gives one order for each stock level.
3. Score each rule. One scorer checks all the rules. It also records how much work each method needs.
4. Make a choice. Compare the scores and costs. Change the delivery fee, repeat the test, and explain which method fits the manager.

I can check the plan with one row per method for each fee. Each row needs a rule, a score and a cost. The last part uses these rows to make the choice.

## 2. Inputs, outputs and data flow

| Part | What goes in | What comes out |
|---|---|---|
| Shop | Shelf size, prices, demand chances and delivery fee | A day simulator, a table of allowed orders, and the model tables P and R |
| Sweep | Simulator, target levels, number of episodes and seed | The level with the best mean return in the trials, its order rule and the days used |
| Value iteration | P, R, allowed orders and discount | The best order at each stock level and the number of updates |
| Q-learning | Stock, order, daily profit, next stock, seed and learning settings | A table of learned values, the order with the highest legal value at each stock level, and the days used |
| Score | Order rule, model, starting stock and discount | Expected profit over time and the gap from the best score |
| Choose | Scores, gaps, costs and spread across seeds | A method for the manager and a reason to change that choice |

Let n be the number of stock levels and m the number of order sizes. P is a number table of shape (m, n, n). For each order and stock level it gives the chance of each next stock level. R is a number table of shape (n, m). The allowed-order table has the same shape and holds true or false. Each final rule picks one whole-number order per stock level.

Check that the chances for each allowed order add up to one. Check that every order fits on the shelf before scoring a rule. If the values keep changing too much, check the update before using its score as the best score.

## 3. Constraints, assumptions and the reason for the split

Only value iteration gets P and R to find its rule. The sweep and Q-learning use simulated days. The scorer can use the tables after each rule is ready. All rules start with the same stock and use the same discount. To test the fee, change only the fee. To test the day budget, keep the fee fixed.

I could build a separate scorer for each method. That would make it easy to count future profit in different ways. One shared scorer keeps the comparison fair. The main assumption is that the demand chances in the model match the shop. If customers start buying more than before, even an exact score for the old shop can give the manager a poor rule.
