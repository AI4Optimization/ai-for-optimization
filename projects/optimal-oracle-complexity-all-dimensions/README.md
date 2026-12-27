# Optimal oracle complexity across all dimensions

## Setting

Obozov and Gasnikov study convex minimization with exact value and gradient (or subgradient) queries, varying dimension and accuracy together. For smooth convex functions, the gradient is $L$-Lipschitz and a minimizer lies within distance $D$ of the starting point. The target is $f(x)-f^*\leq\delta$.

## Bound

Write $K=D\sqrt{L/\delta}$ and $C_b(v)=b\log(1+v/b)$.

- Smooth convex: matching query complexity of order $1+C_n(K)$.
- $\mu$-strongly convex, $L/\mu\geq2$: replace $n$ by $b=\min\{n,\sqrt{L/\mu}\}$, giving order $1+C_b(K)$.
- The lower bounds allow randomized algorithms with success probability at least $2/3$ on each instance. A deterministic cutting-plane method attains the upper bounds with $O(n^2)$ additional exact real operations per internal iteration.

The paper also treats Lipschitz minimization and separation-based feasibility. It proposes a scalar-work lower bound for deterministic feasibility with free preprocessing; the randomized counterpart remains open. The authors report Lean 4 formalizations of the five matching query-bound pairs.

## Source

Mark Obozov and Alexander Gasnikov, [Optimal Oracle Complexity across All Dimensions with Quadratic Work per Iteration](https://arxiv.org/abs/2612.37288), 2026. AI use was not stated in the inspected preprint. The proofs have not been independently audited here.
