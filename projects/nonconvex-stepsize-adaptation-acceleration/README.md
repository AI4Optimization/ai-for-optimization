# Pure stepsize adaptation acceleration for nonconvex gradient descent

## Status

**Concurrent related work; public preprint.** Chang He's [blog note](https://chang6234.github.io/files/GD_7_4.pdf) is recorded alongside the concurrent paper by Yin Liu, Ziyang Zeng, and Junyu Zhang, [*Near Optimal Pure Stepsize Adaptation Acceleration for Gradient Descent on Nonconvex Optimization*](https://arxiv.org/abs/2611.33931), submitted November 25, 2026. This page records their nonconvex setting separately from the smooth-convex stepsize lower-bound project. The arXiv paper's results are attributed to its authors; no independent proof audit is claimed here.

## Problem and method

The paper studies unconstrained nonconvex optimization with Lipschitz-continuous gradients and Hessians. It asks how much acceleration can be achieved by changing only gradient-descent step sizes, without momentum or extrapolation.

The authors propose Nonconvex Adaptively Clipped Chebyshev (NACC) gradient descent. It adapts reversed-fractal Chebyshev stepsizes and clips them epoch-wise to control their magnitude while retaining the vanilla GD update.

## Reported rates

- For nonconvex objectives with Lipschitz gradients and Hessians, NACC obtains a near-optimal $`\widetilde O(\epsilon^{-7/4})`$ complexity.
- On the convex subclass, the same method, without modification, obtains $`\widetilde O(\epsilon^{-3/4})`$ complexity.
- The paper reports standard quadratic sufficient descent at every iteration, including when stepsizes exceed the conventional GD choice.

The paper also studies adaptive estimates of gradient and Hessian Lipschitz constants and reports numerical comparisons with existing nonconvex acceleration methods.

## Relation to other stepsize results

This is an algorithmic upper-bound result for nonconvex objectives. It is distinct from the smooth-convex lower bounds for predetermined fixed-horizon schedules in [the Ma--Chen stepsize project](../stepsize-accelerated-gd-lower-bound/). Chang He's blog PDF and the arXiv preprint are listed together as blog/concurrent related material; no claim about priority or identical theorem statements is made.

## Verification and provenance

The arXiv abstract identifies the result as a pure stepsize adaptation method and reports the rates above. No AI-use disclosure or independent verification record is asserted on this page.

## References

- Chang He, [blog note (PDF)](https://chang6234.github.io/files/GD_7_4.pdf).
- Yin Liu, Ziyang Zeng, and Junyu Zhang, [*Near Optimal Pure Stepsize Adaptation Acceleration for Gradient Descent on Nonconvex Optimization*](https://arxiv.org/abs/2611.33931), 2026.
