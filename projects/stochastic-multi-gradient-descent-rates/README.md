# Improved convergence rates for stochastic multi-gradient descent

## Status

**External public preprint; author-disclosed AI-assisted proof.** Lisha Chen, [*Improved Convergence Rates for Stochastic Multi-Gradient Descent which Close the Gap: A Proof by AI*](https://arxiv.org/abs/2607.18174), v2, September 6, 2026. The author reports that ChatGPT 5.4 Thinking Extended generated the initial proof strategy for the main SMG result in response to an author-written homework-solution prompt; the author then verified and reorganized the argument. This repository has not independently audited the proofs.

## Setting and results

The paper studies smooth nonconvex stochastic multi-objective optimization and measures stationarity using the norm of the multi-gradient descent algorithm (MGDA) direction, i.e. a Pareto-stationarity measure (PS).

- **Stochastic multi-gradient descent (SMG):** with a constant stepsize and linearly growing mini-batches, the expected squared empirical PS at the output after $T$ iterations is $`\widetilde O(T^{-1})`$. This improves on the prior $`\widetilde O(T^{-1/4})`$ rate for linearly growing batches and does not assume bounded gradients.
- **MoCo:** for the exact-MGDA-update variant with constant batch sizes, the expected squared empirical PS is $`O(T^{-1/2})`$.
- **MoCo+:** for the corresponding exact-MGDA variant, the expected squared empirical PS is $`\widetilde O(T^{-2/3})`$.

Here $T$ is the iteration count and logarithmic factors are suppressed by $`\widetilde O`$. These rates match corresponding single-objective momentum rates up to logarithmic factors.

## Main analytical idea

The analysis uses Lipschitz continuity of the PS measure, defined through the norm of the MGDA direction, instead of the $1/2$-Hölder continuity of the MGDA direction used in the earlier analysis. The paper also includes momentum-based stochastic MGDA results and appendices describing the homework prompt and student-submission LLM disclosures.

## Scope and limitations

- The rates concern the expected squared empirical PS measure at the algorithm's output, under the assumptions specified in the paper.
- The SMG result uses linearly growing mini-batches; the MoCo and MoCo+ statements above concern exact MGDA updates with constant batch sizes.
- This project entry records the authors' result and AI disclosure; no independent proof audit is claimed.

## References

- Lisha Chen, [*Improved Convergence Rates for Stochastic Multi-Gradient Descent which Close the Gap: A Proof by AI*](https://arxiv.org/abs/2607.18174), arXiv:2607.18174v2, 2026.
