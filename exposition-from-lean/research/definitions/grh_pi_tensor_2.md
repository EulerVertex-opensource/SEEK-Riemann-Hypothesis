---
type: definition
title: "Continuous multilinear product map for Fock spaces"
status: draft
depends_on: [grh_fock_space, grh_real_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "piTensor"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "164-168"
  statement_hash: "2c4a02fd57e5"
  proof_hash: "35970b2251a7"
---

## Statement

Let $`\iota`$ and $`T`$ be finite index sets, and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$ be a sign assignment. Define $`\widetilde\varepsilon(\tau,i)=\varepsilon(i)`$ on $`T\times\iota`$.

For a finite index set $`J`$ with sign assignment $`s`$, write $`\mathcal F_s`$ for the [Fock space](grh_fock_space.md), the complex vector space of pointwise-defined functions $`f\colon\mathbb C^J\to\mathbb C`$ that are integrable for $`\mu_J=\pi^{-|J|}\,\mathrm{vol}`$ and satisfy, for every $`x\in\mathbb C^J`$,

```math
f(x)=\int_{\mathbb C^J} f(y)\,\beta_s(y,x)\,\varphi^\circ_\infty(x-y)\,d\mu_J(y),
```

where $`\beta_s=\beta_{\mathrm{Heis}_s}`$ is the bicharacter of the [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_s`$ and $`\varphi^\circ_\infty`$ is the Gaussian vacuum on $`\mathbb C^J`$:

```math
\beta_s(a,b)=\exp\!\left(\frac12\sum_{j\in J}s(j)\bigl(\overline{b_j}a_j-\overline{a_j}b_j\bigr)\right),
\qquad \varphi^\circ_\infty(z)=\exp\!\left(-\frac12\sum_{j\in J}|z_j|^2\right).
```

The norm on $`\mathcal F_s`$ is $`\|f\|_1=\int |f|\,d\mu_J`$. We write $`v\mapsto\bigotimes_\tau v_\tau`$ for the jointly continuous complex multilinear map from $`\prod_{\tau\in T}\mathcal F_\varepsilon`$ to $`\mathcal F_{\widetilde\varepsilon}`$ defined by

```math
\Bigl(\bigotimes_\tau v_\tau\Bigr)(x)=\prod_{\tau\in T}v_\tau(x_\tau),
\qquad x\in\mathbb C^{T\times\iota},\quad x_\tau(i)=x(\tau,i).
```

Evaluation at $`x_\tau`$ is complex linear in $`v_\tau`$, so the product is additive and homogeneous in each input separately. Under $`x\mapsto(x_\tau)_{\tau\in T}`$, the measure $`\mu_{T\times\iota}`$ becomes the product of the measures $`\mu_\iota`$. The product function is therefore integrable and satisfies the bound used in the continuity construction,

```math
\Bigl\|\bigotimes_\tau v_\tau\Bigr\|_1\leq\prod_{\tau\in T}\|v_\tau\|_1.
```

Both the bicharacter and the Gaussian factor over $`T`$, so the reproducing integral of the product is the product of the reproducing integrals of the $`v_\tau`$. This gives the required pointwise reproducing identity in the target. If $`T`$ is empty, the product is $`1`$, giving the constant function $`1`$ on the singleton $`\mathbb C^{T\times\iota}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L164-L168)

```lean
/-- The continuous multilinear map sending a T-indexed family of Fock vectors v_τ to the product
function x ↦ ∏ v_τ(x_τ) in the Fock space on T × ι. -/
def piTensor :
  ContinuousMultilinearMap ℂ (fun _ : T ↦ fockSpace ε) (fockSpace (ε <| @Prod.snd T _ ·)) :=
  MultilinearMap.mkContinuous (.codRestrict (.pi fun _ ↦ .compLinearMap (.mkPiAlgebra ..) fun _ ↦
  (modelEval _).1) _ fun v ↦ ⟨(integrable_map_equiv ..).1 (pi_realMeasure.subst (.fintype_prod
  (v · |>.2.1))), by simpa [realHeis] using! fun _ ↦ congr(∏ τ, $((v τ).2.2 _))⟩) 1 (by aesop)
```
