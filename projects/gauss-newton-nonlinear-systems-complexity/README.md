# Optimal Gauss--Newton complexity for nonlinear systems

## Status

**External public preprint; theorem statements summarized from v1.** Nikita Yudin and Alexander Gasnikov, [*Optimal Gauss-Newton Methods: Lower Complexity Bounds and Matching Algorithms for Nonlinear Systems*](https://arxiv.org/abs/2612.00355), submitted November 30, 2026. This repository has not independently audited the proofs.

## Problem and method class

The paper studies solving nonlinear systems $`F(x)=0`$ when the Jacobian is Lipschitz continuous with constant $L$. A Gauss--Newton-type method observes the residual and Jacobian and chooses updates within the span of Jacobian rows revealed so far. Complexity is measured by the number of linearizations, and progress is measured by residual norm or a scaled stationarity criterion.

## Main results

The paper gives upper and lower complexity bounds for five classes of problems. Its abstract reports the following conclusions:

- Under smoothness alone, reaching an $ε$-short regularized model step in the scaled stationarity measure takes order $`L\Delta/\epsilon^2`$ linearizations, where $\Delta$ is the initial residual-norm gap.
- For solvable systems satisfying a Polyak--Łojasiewicz inequality with constant $\mu$, approximately $`L\|F(x_0)\|/\mu`$ linearizations reduce the residual to scale $`\mu/L`$, after which convergence is superlinear. The lower-bound construction has a Jacobian that remains nondegenerate globally. A positive residual floor contributes a logarithmic accuracy term.
- When the linearized model minorizes the merit function, including systems of convex inequalities, acceleration yields square-root improvements in both the general and sharpness regimes.
- The upper bounds are attained by Nesterov's method of three squares, the norm-model Gauss--Newton method, and accelerated versions. For the method of three squares, the analysis removes a logarithmic factor from the known global estimate and establishes local quadratic convergence under uniform nondegeneracy.

The rate statements above are a high-level abstract summary; consult the paper for the five class definitions, constants, parameter ranges, and precise stationarity criteria.

## Proof and verification status

The paper introduces a chain construction for lower bounds in the PL/nondegenerate regime and gives matching algorithmic upper bounds in the stated parameter ranges. No AI-use statement or independent verification has been recorded here; no independent proof audit has been carried out by this repository.

## Limitations

- The summary does not reproduce all five formal problem classes or theorem-level parameter conditions.
- Complexity counts linearizations within the specified Gauss--Newton span-restricted method class, not arbitrary nonlinear-system solvers.
- This page is not an independent proof verification.

## References

- Nikita Yudin and Alexander Gasnikov, [*Optimal Gauss-Newton Methods: Lower Complexity Bounds and Matching Algorithms for Nonlinear Systems*](https://arxiv.org/abs/2612.00355), 2026.
