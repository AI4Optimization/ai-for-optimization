# Gradient descent is optimal for nonconvex optimization when d ≥ 7

## Setting

Consider unconstrained minimization of a differentiable nonconvex function on $\mathbb R^d$ with a $\beta$-Hölder continuous gradient, $0<\beta\leq1$. The goal is to find $x$ with $\|\nabla f(x)\|\leq\epsilon$. The paper normalizes the initial gap and Hölder constant to at most one and requires success probability at least $1/2$ on every instance.

The oracle returns function values and gradients. The lower bound applies to adaptive randomized first-order algorithms, with dimension fixed.

## Bound

- For Lipschitz gradients ($\beta=1$) and $d\geq7$, the query complexity is $\Theta(\epsilon^{-2})$. Gradient descent is minimax optimal even with randomized algorithms and function values available.
- More generally, for $d\geq7$ the lower bound is $\Omega(\epsilon^{-\min\{(d-1)/3,(1+\beta)/\beta\}})$. Gradient descent matches it when $d\geq\lceil4+3/\beta\rceil$.

## Source

Huanjian Zhou, Chengchang Liu, and Taiji Suzuki, [Gradient Descent is Optimal for Nonconvex Optimization when d ≥ 7](https://arxiv.org/abs/2612.39689), 2026. AI assistance was not stated in the inspected preprint. The proof has not been independently audited here.
