# Nearly-tight oracle complexity of packing and covering linear programs

## Status

**External public preprint; AI-assisted proof with Lean formalization.** Jelena Diakonikolas and Guy Kornowski, [*Nearly-Tight Oracle Complexity of Packing and Covering Linear Programs*](https://arxiv.org/abs/2611.30805), arXiv v1, November 23, 2026. The statements below are summarized from the paper. This repository has not independently audited the proof or rebuilt the Lean artifacts.

## Problem and oracle model

For an entrywise nonnegative matrix $`A\in\mathbb R_+^{m\times n}`$ with no all-zero rows or columns, consider the simplex-simplex packing-covering game

```math
\min_{x\in\Delta_m}\max_{y\in\Delta_n}x^\top A y.
```

An algorithm accesses $A$ through left and right matrix-vector products, $`Av`$ and $`A^\top u`$. The target is a primal-dual pair $`x_{\rm out}\in\Delta_m, y_{\rm out}\in\Delta_n`$ such that

```math
\max_j(A^\top x_{\rm out})_j
\leq(1+\epsilon)\min_i(Ay_{\rm out})_i.
```

The authors show that this game formulation captures $(1+\epsilon)$-approximate solutions to standard packing LPs and their dual covering LPs.

## Main result

A deterministic algorithm uses

```math
O\!\left(\frac{\log(n)\log(mn/\epsilon)}{\epsilon}\right)
```

left/right matrix-vector queries, with $`\widetilde O(\mathrm{nnz}(A)/\epsilon)`$ arithmetic operations and a parallel implementation whose depth is $`\mathrm{polylog}(\mathrm{nnz}(A),1/\epsilon)/\epsilon`$. Here $`\mathrm{nnz}(A)`$ denotes the number of nonzero entries of $A$.

Conversely, any deterministic algorithm using only these matrix-vector queries needs

```math
\Omega\!\left(\frac{\log(1/\epsilon)}{\epsilon}\right)
```

queries in the worst case for $`m=n=\mathrm{poly}(1/\epsilon)`$. Thus the deterministic oracle complexity is tight up to logarithmic factors. The upper bound also improves the error dependence of prior width-independent parallel solvers from $`1/\epsilon^2`$ to $`1/\epsilon`$, while retaining near-linear arithmetic work in the matrix sparsity and $`1/\epsilon`$.

## Technical overview

The algorithm converts the packing-covering game into a scale-invariant linear-log game, then controls a Minty variational inequality using a distance-generating function satisfying relaxed relative Lipschitzness. This yields near-linear dependence on $`1/\epsilon`$ while allowing efficient prox computations. The lower bound constructs hard nonnegative instances for left/right matrix-vector query algorithms, a setting where standard hidden-subspace constructions do not directly apply.

## AI methodology and verification

The paper includes an AI-methodology section and Lean formalization materials. The precise division of work and formalization scope should be taken from the paper and its accompanying artifacts; this project record does not infer that every theorem or argument is formally verified. No independent proof audit has been carried out in this repository.

## Limitations and scope

- The lower bound is for deterministic algorithms and a matrix-vector oracle; it does not establish the corresponding randomized lower bound.
- The stated lower-bound dimensions satisfy $`m=n=\mathrm{poly}(1/\epsilon)`$.
- Query complexity and arithmetic work are distinct measures; the upper bound records both.
- This result concerns packing/covering LPs, not strongly polynomial algorithms for arbitrary linear programs.

## References

- Jelena Diakonikolas and Guy Kornowski, [*Nearly-Tight Oracle Complexity of Packing and Covering Linear Programs*](https://arxiv.org/abs/2611.30805), 2026.
- [Lean artifacts and paper source](https://arxiv.org/html/2611.30805).
