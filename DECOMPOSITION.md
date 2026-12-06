# DECOMPOSITION — the task in named parts, before any code

**Task.** Given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes (a delivery fee), and recommend one route in writing.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| S1 | **Shop and scoring rule** | Defines the shop (stock, order, random demand, daily profit in tenge) and the one rule that scores any policy: its exact expected discounted return from start stock 5 in an endless shop with gamma = 0.95. Regret = optimum minus score. |
| S2 | **Route A: order-up-to sweep** | Tries every rule "top the shelf up to level S" (S = 0..10) by simulating days, and keeps the level with the best simulated return. |
| S3 | **Route B: value iteration** | Uses the model (transition table P and expected reward R) to compute the optimal policy by repeating one-step lookaheads until the values stop moving. |
| S4 | **Route C: Q-learning** | Uses only days of experience: picks orders by epsilon-greedy, updates one table entry per day, then reads off the greedy policy. |
| S5 | **Comparison harness** | Runs S2, S3, S4 on one shop, one gamma, the same ten seeds, scores each with S1, and prints one table (score, regret, days used, backups, spread over seeds). |
| S6 | **Changed condition** | Re-runs S5 with a delivery fee K > 0 per day on which anything is ordered, and then gives the sweep and Q-learning the same number of days (budget comparison). |
| S7 | **Written justification** | Turns the measured numbers and the principles behind each route into a recommendation, the conditions that would reverse it, and what the comparison cannot settle. |

**Boundaries and overlap.** The subproblems are split by *what each one is allowed to know about the shop*: S2 may only simulate, S3 may read P and R, S4 may only live through days. S1 is shared by all of them and is the only place where reward and score are defined, so no route has its own scoring. S5 owns the "same conditions for all" requirement; S6 only changes the shop it is given. To check completeness, take each sentence of the task: three routes (S2, S3, S4), one scoring rule (S1), compare (S5), change one condition (S6), recommend in writing (S7). Each sentence maps to one subproblem and each subproblem to at least one sentence.

**Smaller set?** S5 and S6 could be merged ("run the comparison, twice"). I keep them apart because S6 is where a *condition* changes, and the point of the lab is to see what that does; merging would hide which results come from the lecture shop and which from the fee shop. The three routes cannot be merged because each needs different access to the shop (see section 3).

## 2. Inputs, outputs and data flow

With capacity 10 there are 11 stock levels (states) and 11 order sizes (actions). Only orders that fit on the shelf are legal (`mask`).

| Subproblem | Input | Output |
|---|---|---|
| S1 | shop parameters (capacity, price, unit cost, holding cost, shortage cost, demand probabilities, fee K); a policy table `probs[s, a]`, shape (11, 11), each row a distribution over legal orders; gamma | `score` (float, tenge) per policy; regret = optimum - score |
| S2 | shop simulator; gamma; number of episodes; seed | best level S (int), its policy table, simulated days used |
| S3 | `p_next[a, s, s2]` shape (11, 11, 11); `reward[s, a]` shape (11, 11); `mask`; gamma | `q[s, a]` from the backup, then `V` shape (11,), policy table, number of sweeps, number of backups |
| S4 | the shop as a step-by-step environment (stock in, order out, reward and next stock back); gamma; number of days; seed; epsilon, alpha | `q[s, a]` shape (11, 11) with -inf on illegal orders, greedy policy table, days used |
| S5 | one shop, gamma, seeds 0..9, the three route functions | table: score, regret, days, backups, sd/min/max over seeds |
| S6 | fee K, day budgets (1,000 ... 100,000) | table of regret vs fee; table of Q-learning vs sweep regret at equal days |
| S7 | the tables from S5 and S6, `results.json` | `JUSTIFICATION.md` |

**Data flow.**
1. S1 defines the shop and the scoring rule.
2. S2, S3, S4 each take the shop (and only what their route is allowed to take from it) and each produce a policy table.
3. S5 passes every policy table to S1 for scoring and collects the results into one table. The optimum is S3's score.
4. S6 repeats steps 1-3 with fee K and with equal day budgets.
5. S5 and S6 results are saved to `results.json`.
6. S7 reads only numbers that appear in those tables.

**Could one subproblem be implemented alone?** Yes. S3 needs only the shapes above: its backup is `q[s, a] = R[s, a] + gamma * sum over s2 of P[a, s, s2] * V[s2]`. S4 needs only the two update rules and the legality mask.

**When something goes wrong.**
- A policy that puts weight on an order that does not fit is rejected by the policy table (error), so no route can return an illegal policy silently.
- Value iteration stops when `V` stops moving; if it did not converge, the sweep count would show it and the optimum could not be trusted as the optimum.
- Q-learning keeps -inf on illegal orders so the greedy choice cannot pick them; the self-checks run before any experiment, so a wrong backup or update is caught before its numbers are used.
- The sweep needs at least 2 episodes per level to have a standard error; for the smallest budgets it uses more days than the budget, and the table reports the days actually used.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**
- All three routes: same shop, same gamma = 0.95 (below 1, so the endless-shop score is defined), same ten seeds, same scoring rule (S1). Nothing but the route differs.
- S2 may only simulate days; S3 may read P and R but draws no days; S4 may use only experienced days and never sees P or R.
- Orders must fit on the shelf (stock + order <= capacity).
- Numpy only, no API key or GPU. Every number in the write-up must be one the notebook printed.

**Assumptions** (and where each matters).
- Demand is random, independent across days, and has a fixed known distribution. This matters for S3 (P is built from it) and S1.
- Lead time is zero and unmet demand is lost. This is what makes the stock alone a sufficient state, for all routes.
- Prices and demand are synthetic, not calibrated to a real shop. This limits S7: conclusions are about this shop.
- An endless shop with gamma = 0.95 is a fair stand-in for a long-running shop. This matters for S1 and S3.
- The fee is paid once per day with any order, whatever its size. This defines S6.
- Ten seeds are enough to see the spread of the randomized routes. This matters for S5 and S7.

**Why this split.** The three routes differ in *what they need from the shop* (a simulator, a model, only experience), and that difference is the main thing the lab asks us to compare, so each gets its own subproblem. A fixed scoring subproblem (S1) shared by all keeps the comparison fair.

**Alternative split considered and rejected.** Split by lifecycle stage instead: "collect data", "fit a policy", "evaluate". I rejected it because the stages do not exist for every route: value iteration collects no data, the sweep fits nothing (it just picks the best tried level), and Q-learning collects and fits in the same loop. The split would have empty or forced stages, and it would hide the central difference between the routes, which is what each one needs as input.

**The single assumption that would hurt most if wrong.** That the demand distribution used by value iteration, and by the exact scoring rule, is the true demand of the shop. The score is computed from the same model that value iteration solves, so it favors value iteration by construction. If real demand differed (a trend, a season), value iteration's "optimal" policy would be optimal for the wrong shop, and the experience-based routes could do better in practice. This comparison cannot detect that.
