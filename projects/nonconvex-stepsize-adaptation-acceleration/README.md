# Pure stepsize adaptation acceleration for nonconvex gradient descent

## Status

**Concurrent related work; public preprints.** Chang He's [blog note](https://chang6234.github.io/files/GD_7_4.pdf) reports the no-logarithm rate described below; the corresponding Chang He and Xiaotian Jiang paper is [*Gradient Descent Achieves $O(\varepsilon^{-7/4})$ Convergence*](https://arxiv.org/abs/2611.31917). A separate concurrent paper by Yin Liu, Ziyang Zeng, and Junyu Zhang, [*Near Optimal Pure Stepsize Adaptation Acceleration for Gradient Descent on Nonconvex Optimization*](https://arxiv.org/abs/2611.33931), submitted November 25, 2026, proposes NACC and reports rates with logarithmic factors. These are distinct works in the nonconvex setting, recorded separately from the smooth-convex stepsize lower-bound project. Results are attributed to the respective authors; no independent proof audit is claimed here.

## Problem and method

The paper studies unconstrained nonconvex optimization with Lipschitz-continuous gradients and Hessians. It asks how much acceleration can be achieved by changing only gradient-descent step sizes, without momentum or extrapolation.

The authors propose Nonconvex Adaptively Clipped Chebyshev (NACC) gradient descent. It adapts reversed-fractal Chebyshev stepsizes and clips them epoch-wise to control their magnitude while retaining the vanilla GD update.

## Reported rates

- Chang He's blog note and the corresponding He--Jiang paper report $`O(\epsilon^{-7/4})`$ gradient evaluations for lower-bounded nonconvex objectives with Lipschitz-continuous gradients and Hessians, with **no logarithmic factor** in the stated rate.
- The distinct Liu--Zeng--Zhang NACC paper reports a near-optimal $`\widetilde O(\epsilon^{-7/4})`$ complexity for nonconvex objectives with Lipschitz gradients and Hessians; the tilde suppresses logarithmic factors.
- On the convex subclass, the same method, without modification, obtains $`\widetilde O(\epsilon^{-3/4})`$ complexity.
- The paper reports standard quadratic sufficient descent at every iteration, including when stepsizes exceed the conventional GD choice.

The paper also studies adaptive estimates of gradient and Hessian Lipschitz constants and reports numerical comparisons with existing nonconvex acceleration methods.

## Relation to other stepsize results

This is an algorithmic upper-bound result for nonconvex objectives. It is distinct from the smooth-convex lower bounds for predetermined fixed-horizon schedules in [the Ma--Chen stepsize project](../stepsize-accelerated-gd-lower-bound/). Chang He's blog PDF and the arXiv preprint are listed together as blog/concurrent related material; no claim about priority or identical theorem statements is made.

## Verification and provenance

The arXiv abstracts identify the methods and rates above. Chang He's blog PDF is linked as its own source and the He--Jiang arXiv paper is listed as the corresponding publication. No AI-use disclosure or independent verification record is asserted on this page.

## References

- Chang He, [blog note (PDF)](https://chang6234.github.io/files/GD_7_4.pdf).
- Chang He and Xiaotian Jiang, [*Gradient Descent Achieves $O(\varepsilon^{-7/4})$ Convergence](https://arxiv.org/abs/2611.31917), 2026.
- Yin Liu, Ziyang Zeng, and Junyu Zhang, [*Near Optimal Pure Stepsize Adaptation Acceleration for Gradient Descent on Nonconvex Optimization*](https://arxiv.org/abs/2611.33931), 2026.
