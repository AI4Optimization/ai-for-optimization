# Open problems

This directory records the open-problem benchmark and preserves resolved questions with links to the resulting projects. Each page fixes the mathematical setting and oracle model before stating the desired bound or its resolution.

Mathematical status, AI provenance, and benchmark eligibility are recorded separately for resolved questions. AI involvement is unknown unless supported by a disclosure; a public solution predating a problem's listing is excluded from benchmark success/failure counts.

| Directory | Question | Status |
| --- | --- | --- |
| [`stochastic-bilevel`](stochastic-bilevel/) | Tight lower bounds for fully first-order stochastic bilevel optimization | Resolved for the standard bounded-variance oracle by [Gu, Wu, and Yang (2026)](https://arxiv.org/abs/2609.21905); finite-order $`\Theta(\epsilon^{-4-2/p})`$ follow-up by [Pan and Yang (2026)](https://arxiv.org/abs/2610.01843v1); [project](../projects/stochastic-bilevel-first-order-lower-bound/) |
| [`finite-sum-nonconvex`](finite-sum-nonconvex/) | Polynomial finite-sum dependence in nonconvex lower bounds | Resolved by Peng, Tang, and Jia (2026); author-disclosed AI assistance; solution predates benchmark entry; [project](../projects/finite-sum-nonconvex-tight-complexity/) |
| [`nonconvex-concave-minimax`](nonconvex-concave-minimax/) | Tight deterministic NC--C minimax complexity | Resolved for deterministic methods; [project](../projects/nc-c-minimax-tight-complexity/) records disclosed AI assistance; [related stochastic methods](nonconvex-concave-minimax/#related-stochastic-methods) recorded separately, AI involvement unknown |
| [`pl-minimax`](pl-minimax/) | Tight two-sided PL--PL minimax complexity | Resolved by [the matching lower bound](https://openreview.net/forum?id=PlfFyV6wbZ) |
| [`zeroth-order-nonsmooth-nonconvex`](zeroth-order-nonsmooth-nonconvex/) | Joint $`d,\delta,\epsilon`$ lower bound with stochastic values | Resolved by [Xia and Yuan (2026)](https://arxiv.org/abs/2610.19652) |
| [`deterministic-nonsmooth-nonconvex`](deterministic-nonsmooth-nonconvex/) | Deterministic/noiseless Goldstein-stationarity lower bound | Resolved by the AI-assisted proof of [Kornowski (2026)](https://arxiv.org/abs/2609.17780) |
| [`zeroth-order-smooth-convex`](zeroth-order-smooth-convex/) | Smooth exact-value zeroth-order lower bound | Resolved for adaptive randomized algorithms with unrestricted queries by [Dorn et al. (2026)](https://arxiv.org/abs/2610.00345v1); [project](../projects/zeroth-order-smooth-convex-deterministic-lower-bound/) |
| [`zeroth-order-smooth-nonconvex`](zeroth-order-smooth-nonconvex/) | Smooth nonconvex exact-value zeroth-order lower bound | Resolved by [Xia and Yuan (2026), Theorem 2.3](https://arxiv.org/abs/2610.19652); [project](../projects/zeroth-order-nonconvex-ball-lower-bound/) |
| [`bandit-convex-regret`](bandit-convex-regret/) | Tight dimension dependence in bandit convex regret | Open |

An open-problem page should specify the objective class, domain and regularity assumptions, oracle, admissible algorithms, output criterion, cost convention, known upper and lower bounds, and the exact gap to close.
