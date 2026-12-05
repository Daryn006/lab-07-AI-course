# Which order rule should the shop use?

## 1. What was held identical

Each method ran in the same shop for each fee. The shelf started with 5 units. The discount was 0.95. This means that money tomorrow counts a little less than money today. Part 3 and Part 4b use the same exact score for every finished rule. The score is the expected total profit over time, in tenge.

The lab gave us the shop, the sweep, the scorer and the loops that run each method. The new code does three jobs. It calculates the Bellman update, picks an order, and updates a Q value after one day. Both notebook checks passed. One check compares the Bellman result with the daily shop rules. The other checks which orders the learner picks and how one day changes one Q value. These small tests check the code. The full shop runs show how good the rules are.

## 2. Why each route behaves as it does

**Sweep.** Pick a target and fill the shelf up to it. Try each target in the simulator and keep the best one. With free delivery, all ten runs picked 4. With a fee of 200 tenge, the sweep still picked 4. Its rule can order one unit today even if waiting would save a delivery fee.

**Value iteration.** For each order, add today's expected profit to the discounted value of the next stock level. Use the demand chances to average those next values. Keep the best legal order and repeat. The discount makes the effect of later changes smaller. With the fee, the best rule was simple: wait while stock is above 2. At 2 or less, fill up to 6. This puts more units in one delivery. The method needs a good model of demand.

**Q-learning.** The learner tries an order and sees the profit and next stock. It moves the value of that order towards the profit plus the discounted best value at the next stock level. It sometimes tries a random legal order. Some orders get little practice. This helps explain why different runs got different scores. At the end of a training episode, the update still counts the future value of the stock. The shop can stay open the next day.

## 3. What was measured

The sweep and Q-learning used the same ten seeds, 0 to 9. A seed sets the random choices for a run. Using the same list gives both methods the same set of test seeds. Value iteration ran once for each fee. It uses no sample days. The table shows days per run. SD shows how much the scores varied across runs.

| Fee | Method | Days | Mean score | Score SD | Mean regret |
|---:|---|---:|---:|---:|---:|
| 0 | Sweep | 33,000 | 8,460.2 | 0.0 | 0.0 |
| 0 | Value iteration | 0 | 8,460.2 | — | 0.0 |
| 0 | Q-learning | 100,000 | 8,421.0 | 41.5 | 39.2 |
| 200 | Sweep | 33,000 | 5,082.2 | 0.0 | 983.3 |
| 200 | Value iteration | 0 | 6,065.5 | — | 0.0 |
| 200 | Q-learning | 100,000 | 5,979.3 | 108.2 | 86.2 |

I chose the 200-tenge fee because the fee test showed a cost to filling the shelf too often. Regret is the best score for that fee minus the method's score. It tells the manager how many tenge the rule loses against the best rule in the same shop.

The learner used epsilon = 0.2. Its first step size was 0.5. After n earlier updates for the same stock and order, the step size was 0.5 / (1 + n / 50). Part 4c kept these settings and the ten seeds. Here are the results for the 200-tenge fee.

| Q days | Sweep days | Mean Q regret | Mean sweep regret |
|---:|---:|---:|---:|
| 1,000 | 2,200 | 641.8 | 1,004.2 |
| 3,000 | 2,200 | 351.4 | 1,004.2 |
| 10,000 | 9,900 | 204.6 | 1,004.2 |
| 30,000 | 29,700 | 46.2 | 983.3 |
| 100,000 | 99,000 | 86.2 | 983.3 |

The sweep tests whole episodes for every target. Its smallest test needs 2,200 days, so the first row gives it extra days. Q-learning had lower mean regret in every row. Its own result was better at 30,000 days than at 100,000 days.

## 4. The choice, and what would reverse it

For a manager who knows the demand chances and costs, I choose value iteration. With the fee of 200, it gave 6,065.5 tenge. It used 24,882 updates and zero shop days. In the main test it earned 983.3 tenge more than the sweep and 86.2 more than Q-learning on average. In a real shop, each trial takes a day. A bad order can lose money that day.

If the manager has only a simulator, my choice depends on the fee. With free delivery, the sweep found the best rule in all ten runs. With the 200-tenge fee, I would use Q-learning. It can learn when to wait and when to place a bigger order. If the manager has only past sales, I would first check which orders the shop actually tried. Past sales give little evidence about orders the shop never made.

## 5. What this comparison cannot settle

For free delivery, the mean Q gap was 39.2 tenge after 100,000 days. Its score SD across ten seeds was 41.5. With the fee, the gap was 86.2 and the SD was 108.2. In both cases the gap was smaller than the spread. One run gives a weak picture of the average result.

The tests used one demand pattern and one set of learning settings. Next I would try new seeds at each budget and compare the two methods for each seed. Then I would change demand and repeat the test. I would use the waiting rule in a real shop only after checking that its demand looks like the demand in this lab.

## 6. AI-use declaration

I used OpenAI Codex for this lab. It read the task and helped split the work into parts. It wrote the plan and saved it in the first commit. It wrote the Bellman update, the order choice and the Q update. It also chose the delivery fee and ran the notebook. The shop code and the test functions came from the lab.

Codex used the saved run to make the tables. It wrote the explanation of the results and the choice for the manager. I asked for simple English, so it rewrote both documents in short sentences. The notebook outputs and results.json show the numbers used here.
