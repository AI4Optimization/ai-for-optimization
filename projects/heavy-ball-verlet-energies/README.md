# Heavy-ball acceleration beyond quadratics via Verlet energies

## Status

**External public preprint.** Antonio Orvieto, [arXiv:2612.10227](https://arxiv.org/abs/2612.10227), v1 submitted December 7, 2026. [BibTeX](references.bib)

## Bound

For smooth strongly convex objectives with fixed parameters and bounded initial gap, the Verlet-energy analysis gives $`O(\kappa^{3/4})`$ gradients per gap halving under a Lipschitz Hessian. Under uniform analytic derivative bounds, the rate is $`O(\sqrt\kappa\log\kappa)`$, with a matching lower bound.

## Setting and oracle

Let $`f\in C^2(\mathbb R^d)`$ satisfy $`\mu I\preceq\nabla^2 f(x)\preceq LI`$ everywhere, with $`0<\mu\le L`$. Write $`\kappa=L/\mu`$ and $`F(x)=f(x)-f(x_\star)`$ for the gap to the minimum. Given $`B>0`$, start anywhere with $`F(x_0)\le B`$ and zero initial velocity. Each iteration uses one gradient.

```math
\begin{gathered}
x_{-1}=x_0,\qquad x_{k+1}=x_k+\beta(x_k-x_{k-1})-\alpha\nabla f(x_k),\\
\beta=e^{-h/\sqrt\kappa},\qquad \alpha=\frac{(1+\beta)h^2}{2L}.
\end{gathered}
```

The method chooses $h$ once from the curvature bounds, $B$ and the regularity bounds below. It needs neither higher-derivative queries nor evaluations of the energy used in the proof.

## Last-iterate bounds

Both results give $`F(x_k)\le (8/5)(1-1/\tau)^k F(x_0)`$ for every integer $`k\ge 0`$. Thus $`\lceil\tau\log(8/(5\epsilon))\rceil`$ gradients suffice for $`F(x_k)\le\epsilon F(x_0)`$ when $`0<\epsilon<1`$.

**Lipschitz Hessian ([Theorem 6.1](https://arxiv.org/pdf/2612.10227v1#page=21)).** Assume the Hessian is $`M_3`$-Lipschitz in operator norm on $`\{x:F(x)\le 8B\}`$. For $`M_3\ge 0`$, take

```math
\Gamma=\frac{M_3\sqrt B}{L^{3/2}},\qquad
h=\frac{1}{4\sqrt{1+\Gamma\sqrt\kappa}},\qquad
\tau=48\sqrt\kappa\sqrt{1+\Gamma\sqrt\kappa}.
```

Halving the gap takes $`O(\kappa^{3/4})`$ gradients for fixed $`\Gamma`$. Orvieto leaves open whether the exponent can be improved for fixed $`\Gamma>0`$. When $`\Gamma\sqrt\kappa`$ stays bounded, including $`M_3=0`$, the formula gives $`O(\sqrt\kappa)`$.

**Uniform analytic radius ([Theorem 7.2 and Corollary 7.3](https://arxiv.org/pdf/2612.10227v1#page=24)).** Assume $`f\in C^\infty`$ and $`\|D^j f(x)\|_{\mathrm{op}}\le j!L\rho_f^{2-j}`$ for all $x$ and integers $`j\ge 3`$, with $`\rho_f>0`$. Choosing $h$ by comparing the two steps in (7.4) gives

```math
\rho=\rho_f\sqrt{L/B},\qquad
\tau=\frac{160\sqrt\kappa(1+\log\kappa)}{17\min\{1,\rho\}}.
```

For fixed $`0<\rho<\infty`$, halving the gap takes $`O_\rho(\sqrt\kappa(1+\log\kappa))`$ gradients. [Theorem 7.4](https://arxiv.org/pdf/2612.10227v1#page=26) shows the logarithm is necessary. For each $`\kappa`$, choose any one pair $`(\alpha,\beta)`$ that guarantees convergence for every admissible objective and start. For sufficiently large $`\kappa`$, the worst-case time to first halve the gap is $`\Omega_\rho(\sqrt\kappa\log\kappa)`$ even in dimension three.

## Proof idea and scope

One heavy-ball step is a Störmer–Verlet step between two damping updates. A corrected energy bounds the drift during the undamped step, allowing damping to yield a geometric decrease. The lower bound combines a cycle that rules out too little damping with slow progress on a weak quadratic mode.

[Goujaud, Taylor and Dieuleveut](https://arxiv.org/abs/2307.11291v2) rule out uniform acceleration of fixed-parameter heavy-ball on the full smooth strongly convex class. Here the tuning uses higher regularity and a bound on the starting gap. By smoothness, the allowed starts include a ball of radius $`\sqrt{2B/L}`$ around $`x_\star`$ even as $`\mu`$ decreases. The repository's [deterministic](../heavy-ball-logfree-lower-bound/) and [randomized](../heavy-ball-randomized-schedules/) schedule results concern general smooth convex objectives.

## Provenance and verification

In [AI assistance](https://arxiv.org/pdf/2612.10227v1#page=4), Orvieto reports developing the initial Lipschitz-Hessian proof with GPT-5.6 Sol by extending his quadratic Lyapunov argument. Follow-up prompts about long-time energy conservation led to the analytic bound. He revised the proofs and exposition with GPT-6.0 Astra and Moonshot Kimi K3, and credits GPT-6.2 Astra Ultra with suggesting the comparison of energy corrections that improved the analytic constant. The disclosure describes the prompts without linking a transcript.

The repository check covered Lemma 3.7's parameter conversion, the two relative-error counts and the scope of Theorem 7.4. In particular, the Lipschitz-Hessian step satisfies $`\Gamma h^2\le 1/(16\sqrt\kappa)`$, as required to pass from (6.4) to (5.2), and $`12\sqrt\kappa/h=\tau`$. The proofs have not been independently audited here.
