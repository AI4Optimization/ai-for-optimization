# Accelerated Second-Order Methods for Monotone Equations under Higher-Order Smoothness

## Status

**External public preprint.** Kimon Antonakopoulos and Stephen J. Wright, [arXiv:2612.10213](https://arxiv.org/abs/2612.10213), v1 submitted December 7, 2026. [BibTeX](references.bib)

## Bound

For an unconstrained monotone equation with Lipschitz second derivative, exact operator values and full Jacobians give residual $`O(HD^3/T^4)`$ after $T$ outer iterations. Operator, Jacobian, and linear-solve counts are each $`O(T\log(2+\kappa T))`$.

## Problem and oracle

Find a zero of a monotone $`C^2`$ map $`A:\mathbb R^n\to\mathbb R^n`$. Assume a zero $`x^\star`$ exists and $`\partial^2 A`$ is globally $L$-Lipschitz in the induced bilinear norm, with $`L\ge 0`$. The Jacobian may be nonsymmetric. The algorithm can query exact values $`A(w)`$ and full Jacobians $`\partial A(w)`$ anywhere in $`\mathbb R^n`$. It has no tensor or exact proximal oracle.

## Residual and total work

Supply $`H>0`$ with $`H\ge L`$ and $`D>0`$ with $`D\ge\|x_0-x^\star\|`$. For every integer $`T\ge 1`$ and $`\lambda\in[1/400,1]`$, [Theorem 4.1](https://arxiv.org/pdf/2612.10213v1#page=12) bounds the residual at the last accepted point of Algorithm 1 by

```math
\|A(u_{T-1})\|\le\frac{1728HD^3}{\lambda T^4}.
```

For any compact test set $`\mathcal X`$ containing $`x^\star`$, the restricted Minty gap $`\sup_{z\in\mathcal X}\langle A(z),u_{T-1}-z\rangle`$ is at most the right-hand side times $`3D+\sup_{z\in\mathcal X}\|z-x_0\|`$. The test set places no constraint on queries or the output.

The algorithm returns $`x_0`$ immediately if $`A(x_0)=0`$. Otherwise, the $T$ outer iterations take fewer than $`500T`$ reflected steps. The counts of operator evaluations, full-Jacobian evaluations and nonsymmetric linear solves **each** satisfy

```math
O\!\left(T\log(2+\kappa T)\right),\qquad
\kappa=1+\frac{\|\partial A(x_0)\|}{HD^2}.
```

The bound includes all inner iterations and failed trials. Its constants are numerical and uniform in $`\lambda`$. Arithmetic is exact, and dense elimination costs an additional $`O(n^3)`$ operations per solve.

For $`\epsilon>0`$, [Corollary 4.23](https://arxiv.org/pdf/2612.10213v1#page=34) sets $`T=\max\{1,\lceil(1728HD^3/(\lambda\epsilon))^{1/4}\rceil\}`$ to reach residual at most $`\epsilon`$. With unknown distance, [Proposition 4.24](https://arxiv.org/pdf/2612.10213v1#page=35) doubles a positive distance guess, checks the residual and accounts for rejected runs separately. It still requires $H$.

## Method and comparisons

The [accelerated Halpern method of Zhang et al.](../halpern-high-order-mvi/) achieves the exponent four at $`p=3`$ with access to $`\partial^2 A`$. Antonakopoulos and Wright implement that outer schedule using an anchored proximal solver. Averaging values at $`w+s`$ and $`w-s`$ recovers the quadratic Taylor term to cubic accuracy. Newton continuation solves the regularized model with full Jacobians. The result requires stronger smoothness than the general $`p=2`$ guarantee, and the reflected points can leave a constrained domain.

For fixed data as $`\epsilon\to 0`$, each oracle count is $`O(\epsilon^{-1/4}\log(1/\epsilon))`$. The authors leave open whether the logarithm can be removed. The concurrent [LongTails technical note](https://github.com/k3nfalt/longtails/blob/7d8f2a0683821ef58b9e02ddbedb9eb9f995218f/LongTails/Theorems/HomotopyNewtonMonotone.md) gives $`O(\epsilon^{-1/4}\log^2(1/\epsilon))`$ calls per oracle with a supplied initial Jacobian norm bound and uncharged linear algebra. This comparison uses the note's statement. Its separate Lean proof was not rebuilt here.

## Provenance and verification

In [Authorship and use of AI](https://arxiv.org/pdf/2612.10213v1#page=41), the authors credit GPT-6 Pro with helping correct a symmetry assumption, connect accelerated Halpern iteration to lower-order implementations, develop the reflected model and refine the proofs. They report checking the mathematics manually and using Claude Opus 5.5 for proof checks, experiments, Appendix B and editing. The disclosure describes the research question without linking a transcript.

The repository check covered the residual substitution from Theorem 4.3, the work accounting in Section 4.6 and the accuracy conversion in Corollary 4.23. In the display before [equation (4.92)](https://arxiv.org/pdf/2612.10213v1#page=34), v1 switches from $`\Delta=\|w-x_0\|`$ to $R$. With $`j_0=\|\partial A(x_0)\|`$, Young's inequality gives

```math
j_0+3\sqrt{2Lj_0}\,\Delta+\frac{L}{2}\Delta^2
\le 4j_0+2H\Delta^2.
```

Together with (4.91) this suffices for (4.92). The repository has not independently audited the proofs or reproduced the experiments.
