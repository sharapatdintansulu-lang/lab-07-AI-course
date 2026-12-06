# JUSTIFICATION: which route, and why

All numbers below were printed by my notebook (and are in `results.json`). Unless stated otherwise: gamma = 0.95, scoring = exact expected discounted return in an endless shop from start stock 5, seeds 0..9, Q-learning with step size alpha / (1 + n / half_life), alpha = 0.5, half_life = 50, epsilon = 0.2. "Lecture shop" means fee K = 0; "fee shop" means K = 200 tenge per delivery.

## 1. What was held identical

**Written by me:** `bellman_backup` (value iteration's lookahead), `epsilon_greedy` (the choice) and `q_update` (the Q-learning update). **Supplied:** the shop, the scoring rule (`score_policy`), the drivers (`run_value_iteration`, `run_q_learning`, `run_order_up_to_sweep`) and `compare_strategies`.

Both self-checks passed (`check_bellman_backup: all three tests passed`, `check_q_learning: all tests passed`). They test the backup against the expected reward (v = 0), against reward + gamma * constant (constant v), and against a direct average over the demand distribution; they test that epsilon-greedy picks the best legal order at epsilon = 0, only legal orders at epsilon = 1, and the greedy order 80-93% of the time at epsilon = 0.2; and they test one update by hand (18.7) and that it changes only one entry. They do **not** test that the learner converges, how it explores over many days, or the truncation handling inside the driver. Those are only visible in the results.

**Same for all three routes:** the shop (`SHOP`, then `SHOP_K`), gamma = 0.95, the scoring rule and the ten seeds (`SEEDS`, defined in Part 1 and passed to `compare_strategies`). **Not the same:** the days each route used. In the Part 3 table the sweep used 33,000 days, value iteration 0 and Q-learning 100,000. Value iteration is deterministic, so it ran once (1 run). Part 4c equalises days between the sweep and Q-learning.

## 2. Why each route behaves as it does

**Order-up-to sweep: Monte Carlo estimation inside a restricted family of policies.** It simulates days, averages returns and picks the best of 11 rules that each have one parameter S. It will find the best member of that family, but not a policy outside it. Evidence: in the lecture shop the sweep picked level 4, scored 8,460.2 with sd 0.0, regret 0.0. With the fee it still picked level 4, but the score was 5,082.2 against the optimum 6,065.5 (regret 983.3). The reason is visible in the printed optimal policies: with K = 0 the optimum is "order up to 4 when stock <= 3", which is inside the family; with K = 200 it is "order up to 6 when stock <= 2", which is not, because the family ties the reorder point to the target level. It stops applying whenever the best policy has a shape the family cannot express, and its cost grows with every extra parameter.

**Value iteration: the Bellman optimality backup is a contraction when gamma < 1.** Repeating it converges to the one optimal value function, so with the correct model the policy is exactly optimal. Evidence: regret 0.0 in the lecture shop (386 sweeps, 25,476 backups) and in the fee shop (24,882 backups), with 0 days of experience and 0.01 s per run. It stops applying when the transition table and rewards are not known or wrong (then it is exactly optimal for the wrong shop), and when the table of states becomes too large to write down.

**Q-learning: sampled Bellman backups (stochastic approximation).** Each day nudges one entry towards `r + gamma * max Q(next)`. It needs every (state, order) pair to be visited often enough (hence epsilon-greedy exploration) and step sizes that shrink. I expected it to approach the optimum without being told the model, with some run-to-run noise. The runs confirm it: lecture shop mean regret 39.2 (sd of score 41.5), fee shop mean regret 86.2 (sd 108.2). It stops applying when days are expensive (exploration means deliberately trying bad orders) and when there are too many states for a table.

## 3. What was measured

**Part 3, lecture shop (optimum 8,460.2 tenge, 10 seeds):**

| route | score mean | sd | min | max | regret mean | days | backups |
|---|---|---|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 | 0 |
| value iteration | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 0 | 25,476 |
| Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 | 100,000 |

**Part 4a, how far the best order-up-to rule is from the optimum, by fee:** regret 0.0 (K = 0), 54.3 (50), 352.1 (100), 983.3 (200), 1,896.2 (300), 2,864.5 (400). The best level was 4 every time.

**Why K = 200.** At 50 the loss (54.3) is small. At 200 the best order-up-to rule loses clearly (983.3 of an optimum of 6,065.5), the optimal policy already differs in shape (order up to 6 when stock <= 2), and the shop is still clearly profitable. I did not choose a larger fee, because at 300 and 400 the optimum falls (5,289.4 and 4,568.7) and I wanted a shop that still looks like the lecture one.

**Part 4b, fee shop (K = 200, optimum 6,065.5 tenge, 10 seeds):**

| route | score mean | sd | min | max | regret mean | days | backups |
|---|---|---|---|---|---|---|---|
| order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 | 33,000 | 0 |
| value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 | 0 | 24,882 |
| Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 | 100,000 | 100,000 |

**Part 4c, same days for the sweep and Q-learning (fee shop, regret in tenge):**

| days | Q-learning mean | Q sd | Q max | sweep episodes | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|---|
| 1,000 | 641.8 | 355.3 | 1,424.8 | 2 | 2,200 | 1,004.2 | 1,192.5 |
| 3,000 | 351.4 | 221.3 | 747.6 | 2 | 2,200 | 1,004.2 | 1,192.5 |
| 10,000 | 204.6 | 203.2 | 687.3 | 9 | 9,900 | 1,004.2 | 1,192.5 |
| 30,000 | 46.2 | 40.5 | 135.5 | 27 | 29,700 | 983.3 | 983.3 |
| 100,000 | 86.2 | 108.2 | 373.9 | 90 | 99,000 | 983.3 | 983.3 |

The printed line says Q-learning's mean regret is below the sweep's at all five budgets.

**Why regret and not score.** The score depends on the shop (8,460.2 in the lecture shop, 6,065.5 in the fee shop), and with a fixed fee scores can fall below zero, so a percentage of a score means nothing. Regret is the gap to the optimum of the same shop, in tenge, so it can be compared across shops and routes. **Why the same seeds.** Every route then sees the same demand sequences, so differences come from the routes and not from lucky demand.

## 4. The choice, and what would reverse it

**Recommendation: value iteration, for a manager who knows (or can estimate) the demand distribution and so can write down the transition table.** It reached the optimum in both shops (regret 0.0), needs 0 days of experience and takes 0.01 s per run. For this manager a day of experience is a real day of trading, so a route that needs none has a decisive advantage over the sweep (33,000 days) and Q-learning (100,000 days).

**If the manager does not know the demand model and only has the days that have passed**, the choice is between the sweep and Q-learning, and it depends on the fee. With no fee the sweep is already optimal (regret 0.0, sd 0.0). With K = 200 Q-learning won at every budget on mean regret (for example 46.2 against 983.3 at about 30,000 days), and at 100,000 days even its worst seed (regret 373.9) beat the sweep (983.3). The price is noise: at 1,000 days its worst seed (1,424.8) was worse than the sweep's worst (1,192.5). Note that at 1,000 and 3,000 days the sweep used 2,200 days, more than the budget allowed at 1,000.

**What would reverse the recommendation:**
- The demand distribution is unknown or wrong: then value iteration is optimal for the wrong shop, and Q-learning (or the sweep) is safer.
- The fee is small: at K = 50 the best order-up-to rule loses only 54.3, so the simple sweep is probably enough.
- Experience is cheap (a simulator): then the days used by the sweep and Q-learning stop mattering.
- Many products or stock levels: the transition table and the Q table both grow, and none of the three routes as written would apply.

## 5. What this comparison cannot settle

- **Seeds and shops.** There are ten seeds, one demand distribution, and the full three-route comparison at one fee (200) plus the lecture shop. A different shop could rank the routes differently.
- **Learner settings.** I did not vary alpha = 0.5, half_life = 50 or epsilon = 0.2. Another setting might make Q-learning better or worse.
- **Differences smaller than the spread.** Q-learning's regret at 30,000 days (46.2) and at 100,000 days (86.2) cannot be told apart: the sd at 100,000 days is 108.2, larger than the difference. Likewise in the lecture shop Q-learning's mean regret (39.2) is about the same size as its sd (41.5). The sweep's regret of 983.3 is not noise: with at least 27 episodes it chose level 4 in all ten seeds (sd 0.0), so it is a property of the policy family.
- **Which rankings are solid.** Value iteration over Q-learning over the sweep in the fee shop is solid at 100,000 days, because the worst Q-learning seed (373.9) is still far below the sweep (983.3). Q-learning over the sweep at 1,000 days is not: its sd (355.3) is large and its worst seed is worse.
- **The model assumption.** The score is computed from the same model that value iteration solves, so value iteration is favoured by construction. This comparison cannot show how it behaves when the real demand differs from the model.

**What I would run next:** more seeds (for example 30), several fees, a few settings of alpha, epsilon and half_life, the equal-days comparison also in the lecture shop, and value iteration with a slightly wrong demand distribution. This would tighten the ranking and test the claim in section 4 that value iteration is best for the manager who knows the model; until then the claim holds for this shop and these settings only.

## 6. AI-use declaration

I used AI to understand the task itself by reading the read.me. file. And it helped me with the code and explained what and why we need to use.
