# Tight lower bound for exact-value zeroth-order smooth nonconvex optimization

## Status

**Resolved.** Xia and Yuan (2026, Theorem 2.3) prove the target dimension-dependent lower bound for exact-value queries, including randomized adaptive algorithms.

## Problem definition

Minimize a differentiable, possibly nonconvex function

```math
f:\mathbb R^d\to\mathbb R,
```

assuming that $f$ is bounded below, its gradient is $L$-Lipschitz, and the initial point satisfies

```math
f(x_0)-\inf_x f(x)\leq\Delta.
```

The algorithm must return a point $\widehat x$ satisfying

```math
\mathbb E\|\nabla f(\widehat x)\|\leq\epsilon
```

or, equivalently up to the chosen success convention, $`\|\nabla f(\widehat x)\|\leq\epsilon`$ with constant probability.

## Oracle model

At each adaptively selected query $x_t\in\mathbb R^d$, an exact-value zeroth-order oracle returns only the scalar $f(x_t)$. It returns no gradient, directional derivative, comparison side information, or noisy auxiliary observation.

Algorithms may be adaptive and randomized, may perform unlimited computation between queries, and may choose the final output independently of the queried points. Complexity counts every scalar function evaluation, including evaluations used in finite differences, line searches, initialization, or stopping tests.

Because an exact real value can contain unbounded information, a valid lower bound must work directly in the exact-value model rather than appeal only to finite-precision or noisy-observation arguments.

## Known baseline

For smooth nonconvex optimization, standard first-order lower bounds give

```math
\Omega\!\left(\frac{L\Delta}{\epsilon^2}\right)
```

gradient-oracle calls. Zeroth-order methods generally spend order $d$ function evaluations to reconstruct one gradient-scale direction, suggesting an additional dimension factor. However, multiplying a first-order lower bound by $d$ is not automatic because exact function values and adaptive queries define a different information model.

## Resolution

Xia and Yuan prove that every adaptive randomized exact-value zeroth-order algorithm requires

```math
\Omega\!\left(\frac{dL\Delta}{\epsilon^2}\right)
```

function evaluations in an appropriate nontrivial parameter regime. Under the normalization $L=\Delta=1$, this is

```math
\Omega(d\epsilon^{-2}).
```

The statement should specify the necessary relation among $d$, $L$, $\Delta$, and $\epsilon$, together with whether the guarantee is in expectation or with constant success probability.

## Relation to the smooth convex question

The theorem assumes $\epsilon^2\le c_0L\Delta$ and $d\ge C(L\Delta/\epsilon^2)\log(2+L\Delta/\epsilon^2)$, for universal constants. It lower-bounds worst-case expected query cost for success probability at least $2/3$. In Xia and Yuan's notation, choose $H=L$ and $L_0=\sqrt{L\Delta}$, so $B=\min\{\Delta H,L_0^2\}=L\Delta$. Their Theorem 2.3 then gives the target $\Omega(dL\Delta/\epsilon^2)$. The expected-gradient criterion follows up to a constant rescaling of $\epsilon$ by Markov's inequality. [Xia and Yuan (2026)](https://arxiv.org/abs/2610.19652).

The sibling [smooth convex exact-value problem](../zeroth-order-smooth-convex/) asks for an $\Omega(d\epsilon^{-1/2})$ lower bound under convexity and a bounded domain. This result concerns gradient-norm stationarity and the characteristic $\epsilon^{-2}$ dependence of smooth nonconvex optimization.

## Related stochastic bounded-domain lower bound

[Zhang et al. (2026), Theorem 4.1](https://arxiv.org/abs/2610.00275v1) report a smooth nonconvex lower bound of $`\Omega(dL_0^2H\Delta/\eta^4)`$ for gradient tolerance $`\eta`$, with population gradient Lipschitz constant $`H`$ and sample-Lipschitz second moment at most $`L_0^2`$. It uses stochastic reusable sample-function values, a local objective gap, and a constructed query ball of radius $`\Theta(\Delta/\eta)`$ containing a stationary point. See the [project record](../../projects/zeroth-order-nonconvex-ball-lower-bound/) for the parameter regime and verification status.

This stochastic bounded-domain result has a different oracle and gap model. Xia and Yuan's exact-value lower bound above resolves the unrestricted deterministic objective question.

## References

- [Carmon, Duchi, Hinder, and Sidford, *Lower Bounds for Finding Stationary Points I*](https://arxiv.org/abs/1710.11606)
- [Carmon, Duchi, Hinder, and Sidford, *Lower Bounds for Finding Stationary Points II: First-Order Methods*](https://arxiv.org/abs/1711.00841)
- [Related open problem: exact-value zeroth-order smooth convex optimization](../zeroth-order-smooth-convex/)
- [Zhang et al., *Joint Lower Bounds for Zeroth-Order Nonconvex Optimization on Euclidean Balls*, v1, 2026](https://arxiv.org/abs/2610.00275v1)
- [Xia and Yuan, *On Global Joint Lower Bounds in Zeroth-Order Nonconvex Optimization*, Theorem 2.3](https://arxiv.org/abs/2610.19652)
