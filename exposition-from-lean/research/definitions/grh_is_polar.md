---
type: definition
title: "Polar Laplace-transform condition"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsPolar"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "34-36"
  statement_hash: "ed3cd749e487"
  proof_hash: "e3cc2360becb"
---

## Statement

**Description.** The condition that $`E`$ is polar with residues $`r`$ says that the Borel measurable function $`E:\mathbb{R}\to\mathbb{R}`$ grows at most exponentially, that its transform $`\Phi(s)=\int_0^\infty E(v)e^{(1-s)v}\,dv`$ extends meromorphically to $`\mathbb{C}`$ such that the pointwise product $`s\mapsto(s-1)\Phi(s)`$ is analytic at each point with $`\mathrm{Re}s\ge 1`$ (any singularity at $`s=1`$ is removable and $`r(1)=0`$), and that $`r(\rho)`$ is the residue of $`\Phi`$ at every $`\rho`$ with $`\mathrm{Re}\rho>0`$.

**Definition.** For $`E:\mathbb{R}\to\mathbb{R}`$ and $`r:\mathbb{C}\to\mathbb{C}`$, we say that $`E`$ is polar with residues $`r`$ if $`E`$ is Borel measurable and there exist a real constant $`C`$ and a function $`\Phi:\mathbb{C}\to\mathbb{C}`$ such that all of the following hold.

1. $`\Phi`$ is meromorphic on $`\mathbb{C}`$.
2. For all real $`v\ge 0`$:

   $`\displaystyle |E(v)|\le C\,e^{v}.`$

3. For all $`s\in\mathbb{C}`$ with $`\mathrm{Re}s>2`$:

   $`\displaystyle \Phi(s)=\int_{(0,\infty)}E(v)\,e^{(1-s)v}\,dv.`$

4. The function $`s\mapsto(s-1)\Phi(s)`$ is analytic at every point of $`\{s:\mathrm{Re}s\ge 1\}`$.
5. For every $`\rho\in\mathbb{C}`$ with $`\mathrm{Re}\rho>0`$:

   $`\displaystyle \lim_{z\to\rho,\ z\ne\rho}(z-\rho)\Phi(z)=r(\rho).`$

**Conventions.** $`C`$ is a real constant, as in the bound $`|E(v)|\le C\,e^v`$. The integral is the Lebesgue integral over $`(0,\infty)`$, with $`v`$ viewed in $`\mathbb{C}`$ in the exponential. For $`\mathrm{Re}s>2`$ it converges absolutely, because the integrand is bounded by $`Ce^{(2-\mathrm{Re}s)v}`$. The limit is taken over $`z\to\rho`$ with $`z\ne\rho`$. The growth bound is required only for $`v\ge0`$. $`r`$ is unconstrained where $`\mathrm{Re}\rho\le 0`$. At a point $`\rho`$ with $`\mathrm{Re}\rho>0`$ where $`\Phi`$ is analytic, the limit is $`0`$, so $`r(\rho)=0`$. No $`\chi`$, $`d`$ or primality parameters occur.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L34-L36)

```lean
def IsPolar (E : ℝ → ℝ) (r : ℂ → ℂ) := Measurable E ∧ ∃ C Φ, Meromorphic Φ ∧ (∀ v ≥ 0, |E v| ≤ C *
  v.exp) ∧ (∀ s, 2 < re s → Φ s = ∫ v in Ioi 0, E v * ((1 - s) * v).exp) ∧ AnalyticOnNhd ℂ (fun s ↦
  (s - 1) * Φ s) {s | 1 ≤ s.re} ∧ ∀ ρ, 0 < ρ.re → (𝓝[≠] ρ).Tendsto (fun z ↦ (z - ρ) * Φ z) (𝓝 (r ρ))
```
