# Complexity barriers for nonconvex constrained optimization

## Setting

Hamaguchi, Marumo, and Takeda study deterministic algorithms for
$$
\min_{x\in\mathbb R^n} F(x)=f(x)+g(x),
$$
where $f$ is differentiable and possibly nonconvex, $g$ is proper, closed and convex, and the initial objective gap is bounded by $\Delta$. The constrained case is $g=\delta_{\mathcal C}$ for a nonempty closed convex set $\mathcal C$.

The goal is to find $x$ with $\mathrm{dist}(0,\nabla f(x)+\partial g(x))\leq\epsilon$. The model counts objective derivative oracle calls and proximal oracle calls separately. In the constrained case the latter is a projection oracle.

## Bound

- First-order objective and proximal oracles: each has worst-case complexity $\Theta(\epsilon^{-2})$ under the paper's smoothness and gap assumptions. Each lower bound holds even with unrestricted access to the other oracle, and the hard instances can have quadratic $f$.
- For fixed order $q\geq2$, the optimal objective oracle complexity under the corresponding higher-order smoothness assumptions is $\Theta(\epsilon^{-(q+1)/q})$. The proximal oracle complexity remains $\Theta(\epsilon^{-2})$, as does the optimal total oracle complexity.
- The upper bounds can be attained simultaneously. The paper leaves extensions of the lower bounds to randomized algorithms open.

## Source and AI disclosure

Hiroki Hamaguchi, Naoki Marumo, and Akiko Takeda, [The \(\Omega(\epsilon^{-2})\) Complexity Barrier for Nonconvex Constrained Optimization despite Higher-Order Smoothness](https://arxiv.org/abs/2612.32206), 2026.

The authors report using ChatGPT to explore ideas, develop proof strategies and edit the text. They report developing and verifying the arguments themselves and assume responsibility for the content. The proofs have not been independently audited for this catalog.
