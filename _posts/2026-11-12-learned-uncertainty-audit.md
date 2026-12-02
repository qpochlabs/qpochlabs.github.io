---
title: "When can learned uncertainty be trusted?"
description: "Distributional RL agents' strongest risk claims are refuted 40 to 95 percent of the time against restart-based ground truth; a positive control confirms 97 percent."
image: /assets/blog/learned-uncertainty-audit/refutation_by_stratum.png
date: 2026-11-12
author: Hari Prasad
category: "Trustworthy evaluation"
---

A distributional RL agent does not just tell you how good an action is. It hands you a whole distribution over returns, and people read that distribution: they plot it to interpret the agent, threshold its lower tail to get a risk-sensitive policy, and watch its spread as a safety signal. I wanted to know whether the distribution deserves that. So I checked it the only way that settles the question: restart the simulator from the same state two thousand times, see what the environment actually does, and compare. This is the story of a workshop paper that came out of that check, accepted at the CoRL 2026 Workshop UncertainWM [1].

> **TL;DR**
>
> - At the states where trained QR-DQN, C51 and IQN agents claim their strongest risk trade-offs, 40 to 95 percent of the claims are refuted against 2,000-rollout ground truth, and where the agents place their most confident claims is indistinguishable from random.
> - Not a single claim could be confirmed after false discovery rate control, across 33 agents and three games. On a positive control with risk of known size, the same audit confirms 143 of 147 audited states (97 percent), missing only four states that have no trade-off by construction. The audit works; the claims do not.
> - Acting on the learned risk advice helped in one game and was significantly worse than a coin flip in another, and I found nothing on the model's side that tells the two cases apart.
> - Ensembling, risk-sensitive training and recalibration do not repair it.

## What counts as a risk claim

The agents I audited are the standard deep distributional family: C51 [2], QR-DQN [3] and IQN [4]. Each has a distributional head, the output layer that emits a distribution over the return of every action instead of a single value. The theory already warns that these distributions need not be accurate [5, 6, 7]; what was missing was a measurement at the level of decisions.

A risk-sensitive user departs from the mean-greedy choice only when the two best actions' distributions differ in shape, not just in location. So I score each state by the excess Wasserstein gap: the 1-Wasserstein distance between the top two actions' return distributions minus the absolute difference of their means. It is zero exactly when one action first-order stochastically dominates the other, meaning its return is at least as good at every probability level, and otherwise equals twice the mass by which that dominance is violated. When it is positive the model is claiming a risk trade-off, and those are the claims I test.

## The audit

For each trained agent I collect 2,000 unique states, rank them by the learned excess gap, and sample seven states from each of seven rank strata, from the top half percent of the ranking down to the bottom half. For every audited state and each of its top two actions I restart the environment from a stored snapshot, force the action, follow the greedy policy to termination, and repeat 2,000 times with every copy independently reseeded. That gives the environment's own return distribution for each action and its own excess gap.

Two one-sided tests run per state. A claim is confirmed when the environment's excess exceeds a permutation null built by splitting one action's rollouts in half, which is what estimation noise alone produces at that state's spread. A claim is refuted when the learned excess exceeds the 97.5th percentile of a bootstrap over the real rollouts. Both p-value lists are pooled per game and corrected with Benjamini-Hochberg at a false discovery rate of 0.10 [11]. Figure 1 shows what the audited data looks like.

<figure>
  <img src="/assets/blog/learned-uncertainty-audit/gallery.png" alt="Four rows of audited states, each with the MinAtar environment snapshot on the left and the return CDFs of the two best actions on the right, learned as solid lines and Monte Carlo ground truth as dashed lines; the learned curves cross while the ground truth curves coincide or form a single step." width="560">
  <figcaption>Figure 1 — Audited specimens. Top: a Breakout state where the ball is already lost, so all 2,000 futures return the same value (the dashed step), while the head reports crossing distributions with an excess of 0.44. Middle: top-ranked Seaquest and Asterix states where the true distributions coincide. Bottom: the same signature in C51.</figcaption>
</figure>

## Two ways I fooled myself first

Two earlier versions of this audit produced convincing and wrong conclusions, and both failures apply to any simulator-based validation of a predictive model.

The first was RNG cloning. Snapshotting an environment with `deepcopy` also copies its random number generator, so every "random" rollout replays the same future and the ground truth collapses to a point mass. That audit concluded that all claimed risk was an artifact; I only noticed because a game with random spawns was behaving deterministically.

The second was the noise floor of the empirical Wasserstein distance. Two finite samples from the same distribution do not have an excess of zero; the estimate concentrates around a positive value that decays like the inverse square root of the sample size [10]. At my pilot size of 200 rollouts the 95th percentile of that floor was about 0.22, larger than most true effects, and a fixed threshold "confirmed" two thirds of the claims, all of them noise. Figure 2 measures the floor on a real audited state, and it is why every test is calibrated against a per-state null at the full sample size.

<figure>
  <img loading="lazy" src="/assets/blog/learned-uncertainty-audit/noise_floor.png" alt="Empirical excess between two samples of size n drawn from the same return distribution, plotted against n on a log axis, with the mean and 95th percentile decaying as one over the square root of n and a fixed threshold of 0.05 shown far below the floor at n equals 200." width="420">
  <figcaption>Figure 2 — The noise floor: empirical excess between two n-samples from the same return distribution of a high-variance Breakout state, 300 replications per n. At n = 200 the 95th percentile is about 0.22, so a fixed threshold of 0.05 confirms pure noise.</figcaption>
</figure>

## What the audit found

In the top 2 percent of each QR-DQN agent's own ranking, 84 percent of claims are refuted in Breakout, 84 percent in Seaquest and 66 percent in Asterix, pooled over five seeds. Lower in the ranking the rate falls to near zero, not because the claims get better but because small claims cannot be falsified by a bootstrap test (Figure 3). A truth-blind control settles the reading: permuting each agent's claims across its audited states, so magnitudes stay but placement is random, gives 81 percent top-strata refutation against 79 percent observed. The real heads do no better than chance at placing their strongest claims.

<figure>
  <img loading="lazy" src="/assets/blog/learned-uncertainty-audit/refutation_by_stratum.png" alt="Grouped bar chart of refutation rate by rank stratum for Breakout, Seaquest and Asterix, with rates of 90 percent or more in the top half-percent stratum for Breakout and Seaquest declining to zero below the top quartile, with Wilson 95 percent intervals." width="560">
  <figcaption>Figure 3 — Refutation rate by rank stratum, QR-DQN pooled over five seeds at FDR 0.10. The most confident claims are the least true; below the top quartile refutations disappear because the claims are too small to be provably wrong.</figcaption>
</figure>

The other half of the result is what did not happen. Zero claims were confirmed after correction, in any game, for any algorithm: 0 of 735 QR-DQN states and 0 of 441 each for C51 and IQN. The correlation between learned and true excess is 0.02, 0.05 and minus 0.03 across the games (Figure 4). Under greedy play, the stochasticity of MinAtar [12] does not create trade-offs of the size the heads claim, so this is not real risk being exaggerated. The heads report trade-offs that do not exist at the audited states.

<figure>
  <img loading="lazy" src="/assets/blog/learned-uncertainty-audit/scatter_learned_mc.png" alt="Three scatter plots, one per game, of learned excess against Monte Carlo excess for all 735 audited QR-DQN states, colored by rank stratum, with the top-stratum points lying flat along the bottom far from the identity line." width="620">
  <figcaption>Figure 4 — Learned versus environment-grounded excess for all 735 audited QR-DQN states. A calibrated head would put the dark top-stratum points near the diagonal; instead they lie flat along the floor.</figcaption>
</figure>

**Table 1:** Share of top-2-percent claims refuted at FDR 0.10, by algorithm and game (MinAtar, 3 to 5 seeds per cell).

| Algorithm | Breakout | Seaquest | Asterix |
|-----------|---------:|---------:|--------:|
| QR-DQN    | 84%      | 84%      | 66%     |
| C51       | 81%      | 95%      | 57%     |
| IQN       | 64%      | 79%      | 40%     |

C51 has none of the fixed-point pathologies of quantile TD [5] and IQN has no fixed quantile grid, yet both show the same signature, so the representation is not the cause. What they share is bootstrapped distributional targets from a changing policy under function approximation. A pretrained full-Atari QR-DQN shows it too: all 14 of its top Breakout claims are refuted, with a mean claimed excess of 0.184 against a true excess of 0.000. That audit used 1,000 rollouts per state and action, and the agent was trained without sticky actions, so it is a sanity check at scale rather than an independent replication; on Seaquest the same agent's claims sit at the noise floor and only 2 of 14 can be refuted.

## The audit passes its own test

Zero confirmations invites the objection that the audit is broken. So I built an environment with an answer key: a ten-step corridor where each column offers a safe action worth 0.5 and a gamble worth 0.5 plus or minus a scale shown in the observation. Means are identical, so every nonzero column is a pure risk trade-off of known size. Trained on it, the same QR-DQN architecture and the same audit confirm 143 of 147 audited states (97 percent), missing only four states with no trade-off by construction, with zero false refutations in the top strata and a learned-to-true correlation of 0.92. A faint variant with scales down to 0.05, around the audit's own detection floor, is still confirmed 96 to 100 percent of the time (Figure 5). The MinAtar result is not a power problem.

<figure>
  <img loading="lazy" src="/assets/blog/learned-uncertainty-audit/positive_control.png" alt="Three panels: learned versus true excess on the riskygrid control lying along the diagonal with r equals 0.92; confirmation rate on the faint variant at 96 to 100 percent for every nonzero scale; and FDR-corrected confirmation rates near 100 percent for both controls beside bars at zero for all three MinAtar games." width="640">
  <figcaption>Figure 5 — Positive controls. Where trade-offs exist by construction the ranking follows ground truth (r = 0.92) and 96 to 100 percent of real claims are confirmed; every MinAtar bar on the right is at zero.</figcaption>
</figure>

## Does acting on it matter?

The practical test is whether the learned distribution leads to better decisions. I use CVaR at alpha = 0.1, the mean of the worst 10 percent of returns, as the risk measure. On states where the true CVaR gap between the two actions is decidable, I compared the action the head's CVaR prefers, the mean-greedy action, and the ground-truth-optimal one, scoring each by how often it picks the truly safer action and by its regret, the CVaR given up relative to that optimal choice.

The outcome depends on the game. In Breakout the QR-DQN head picks the truly safer action 81 percent of the time against 44 percent for ignoring risk. In Seaquest it is anti-predictive: 34 percent against 63 percent, below a coin flip, with roughly twice the regret (0.65 against 0.30). In Asterix it is a coin flip. C51 is beaten by mean-greedy in all three games, and IQN shows the same three regimes. Advice that is sometimes helpful and sometimes inverted is harder to use than advice that is uniformly uninformative, and I found no game-independent rule that says which case you are in.

**Table 2:** Share of decidable top-strata states where each chooser picks the truly safer action, and mean CVaR regret, QR-DQN at alpha = 0.1 (n = 27, 35 and 27 states).

| Game     | Learned CVaR | Mean-greedy | Regret (learned / mean) |
|----------|-------------:|------------:|------------------------:|
| Breakout | 81%          | 44%         | 0.20 / 1.36             |
| Seaquest | 34%          | 63%         | 0.65 / 0.30             |
| Asterix  | 52%          | 48%         | 0.20 / 0.26             |

## Where it comes from, and what does not fix it

Three probes tie the artifact to training rather than to skill. The overclaiming is fully formed by 500k steps and unchanged at 3M while the score rises from 8.6 to 14.4 (Figure 6); across all 33 runs, score and refutation are uncorrelated; and sibling seeds of the same game reproduce a median of only 3.8 percent of a top claim's magnitude. Each seed makes up its own spurious claims, a per-state instance of the mixing of aleatoric and epistemic spread (the environment's inherent randomness versus the model's own ignorance) that Clements et al. described at the level of the architecture [8]. Ranking by claim size then selects the largest noise, a winner's curse that puts the least reliable readings exactly where a practitioner looks first.

<figure>
  <img loading="lazy" src="/assets/blog/learned-uncertainty-audit/training_time.png" alt="Line chart over training steps from 0.5 million to 3 million showing the top-strata refutation rate flat between 81 and 88 percent while the training score rises from 8.6 to 14.4." width="420">
  <figcaption>Figure 6 — Full audits of intermediate Breakout checkpoints, three seeds pooled. Refutation is 81, 88, 86 and 83 percent at 0.5, 1, 2 and 3 million steps while the score rises from 8.6 to 14.4; there are no confirmations at any stage.</figcaption>
</figure>

I tried the three repairs the literature suggests. CVaR-greedy training [9] leaves 88 to 98 percent of top claims refuted. A five-member ensemble reduces refutation and recovers eight confirmations in Breakout, but Seaquest and Asterix stay at zero. The sharpest probe is recalibration: the best monotone map from learned to true excess rescues the positive controls completely, but on MinAtar the only map that reduces refutation shrinks the claims to 12 to 22 percent of their size and asserts none of the real trade-offs. It passes by saying nothing. The size of the learned spread carries no usable information about the size of the true trade-off, and rescaling cannot fix that. Whether the head's CVaR ordering points to the safer action is a separate question, and Table 2 shows its answer differs by game.

## What I take from it

A model can emit a valid probability distribution whose spread is still unreliable about the risks that matter, and aggregate scores of fit will not catch it, because the errors concentrate at the states where the model reports the biggest differences. Learned uncertainty should be checked at the decisions where it is used: find the states where it would change a decision, then test whether the implied difference holds up against realized outcomes. That applies to the futures imagined by a learned world model [15] as much as to a return distribution, and the two pitfalls above apply to any simulator-based version of the check. A model that passes should be able to confirm its own top claims.

The scope is deliberately narrow: these are value distributions, not dynamics models; the audit needs a simulator that can be restarted thousands of times; and every number above concerns the top two actions at the audited states of these games. Théate et al. had already found that these heads model the return quantile function poorly in aggregate [14]; this audit adds that the error lands where decisions are made and is not a scale error. As with the counterfactual tests that undid saliency maps for Atari agents [13], a picture of uncertainty is not evidence of uncertainty until it is checked. The paper, with the full statistical details and per-run results, is at [arXiv:2607.11607](https://arxiv.org/abs/2607.11607) [1].

## References

1. Prasad, H. (2026). *Auditing the Risk Claims of Distributional Reinforcement Learning.* [arXiv:2607.11607](https://arxiv.org/abs/2607.11607)
2. Bellemare, M. G., Dabney, W., Munos, R. (2017). *A Distributional Perspective on Reinforcement Learning.* ICML. [arXiv:1707.06887](https://arxiv.org/abs/1707.06887)
3. Dabney, W., Rowland, M., Bellemare, M. G., Munos, R. (2018). *Distributional Reinforcement Learning with Quantile Regression.* AAAI. [arXiv:1710.10044](https://arxiv.org/abs/1710.10044)
4. Dabney, W., Ostrovski, G., Silver, D., Munos, R. (2018). *Implicit Quantile Networks for Distributional Reinforcement Learning.* ICML. [arXiv:1806.06923](https://arxiv.org/abs/1806.06923)
5. Rowland, M. et al. (2023). *An Analysis of Quantile Temporal-Difference Learning.* [arXiv:2301.04462](https://arxiv.org/abs/2301.04462)
6. Lyle, C., Bellemare, M. G., Castro, P. S. (2019). *A Comparative Analysis of Expected and Distributional Reinforcement Learning.* AAAI. [arXiv:1901.11084](https://arxiv.org/abs/1901.11084)
7. Rowland, M. et al. (2023). *The Statistical Benefits of Quantile Temporal-Difference Learning for Value Estimation.* ICML. [arXiv:2305.18388](https://arxiv.org/abs/2305.18388)
8. Clements, W. R. et al. (2019). *Estimating Risk and Uncertainty in Deep Reinforcement Learning.* [arXiv:1905.09638](https://arxiv.org/abs/1905.09638)
9. Keramati, R., Dann, C., Tamkin, A., Brunskill, E. (2020). *Being Optimistic to Be Conservative: Quickly Learning a CVaR Policy.* AAAI. [arXiv:1911.01546](https://arxiv.org/abs/1911.01546)
10. Fournier, N., Guillin, A. (2015). *On the Rate of Convergence in Wasserstein Distance of the Empirical Measure.* Probability Theory and Related Fields. [doi:10.1007/s00440-014-0583-7](https://doi.org/10.1007/s00440-014-0583-7)
11. Benjamini, Y., Hochberg, Y. (1995). *Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.* JRSS-B. [doi:10.1111/j.2517-6161.1995.tb02031.x](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)
12. Young, K., Tian, T. (2019). *MinAtar: An Atari-Inspired Testbed for Thorough and Reproducible Reinforcement Learning Experiments.* [arXiv:1903.03176](https://arxiv.org/abs/1903.03176)
13. Atrey, A., Clary, K., Jensen, D. (2020). *Exploratory Not Explanatory: Counterfactual Analysis of Saliency Maps for Deep RL.* ICLR. [arXiv:1912.05743](https://arxiv.org/abs/1912.05743)
14. Théate, T. et al. (2021). *Distributional Reinforcement Learning with Unconstrained Monotonic Neural Networks.* [arXiv:2106.03228](https://arxiv.org/abs/2106.03228)
15. Chua, K., Calandra, R., McAllister, R., Levine, S. (2018). *Deep Reinforcement Learning in a Handful of Trials using Probabilistic Dynamics Models.* NeurIPS. [arXiv:1805.12114](https://arxiv.org/abs/1805.12114)
