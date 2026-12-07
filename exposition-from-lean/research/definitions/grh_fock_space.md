---
type: definition
title: "Fock space as the L¹ model of the real Heisenberg datum on ℂ^ι"
status: draft
depends_on: [grh_real_heis, grh_real_measure, grh_heisenberg_is_vacuum, grh_is_vacuum_model, grh_model_submodule]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "fockSpace"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "19-19"
  statement_hash: "1ef956397992"
  proof_hash: "35dfc30a9dc1"
uses_definitions: []
---

## Statement

Let $`\iota`$ be a finite set (possibly empty), $`n=|\iota|`$, and $`\varepsilon\colon\iota\to\{\pm1\}`$. For $`a,b\in\mathbb C^\iota`$ put $`\langle a,b\rangle_\varepsilon=\sum_i\varepsilon_i\,\overline{a_i}\,b_i`$, which is conjugate-linear in $`a`$.

Data:
- $`W=\mathbb C^\iota`$, with its product topology and Borel $`\sigma`$-algebra.
- The [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$, with bicharacter $`\beta(x,y)=\exp\bigl((y^*J_\varepsilon x-x^*J_\varepsilon y)/2\bigr)=\exp\bigl((\langle y,x\rangle_\varepsilon-\langle x,y\rangle_\varepsilon)/2\bigr)=\exp(i\mathrm{Im}\langle y,x\rangle_\varepsilon)`$. Here $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ and $`y^*`$ is the conjugate transpose. It is continuous, has modulus $`1`$, is multiplicative in each variable, and satisfies $`\beta(x,x)=1`$.
- The [measure](grh_real_measure.md) $`\mu_\iota=\pi^{-n}\cdot{}`$Lebesgue measure on $`\mathbb C^\iota`$.
- The Gaussian vacuum $`\varphi^\circ_\infty(x)=\exp(-x^*x/2)=\exp(-\sum_i|x_i|^2/2)`$. It is a [vacuum](grh_heisenberg_is_vacuum.md) for $`(\mathrm{Heis}_\varepsilon,\mu_\iota)`$.

Definition: we write $`\mathcal F_\varepsilon`$ for the Fock space, the [vacuum model](grh_is_vacuum_model.md) of $`\mathrm{Heis}_\varepsilon`$. It is the [complex reproducing subspace](grh_model_submodule.md) $`\mathcal S(\mathrm{Heis}_\varepsilon)`$ of the space of functions $`\mathbb C^\iota\to\mathbb C`$, consisting of the functions $`c\colon\mathbb C^\iota\to\mathbb C`$ such that
1. $`c`$ is integrable with respect to $`\mu_\iota`$, and
2. for every $`x\in\mathbb C^\iota`$,
   $`c(x)=\int_{\mathbb C^\iota}c(y)\,\beta(y,x)\,\varphi^\circ_\infty(x-y)\,d\mu_\iota(y)`$,
   where $`\beta(y,x)=\exp\bigl((\langle x,y\rangle_\varepsilon-\langle y,x\rangle_\varepsilon)/2\bigr)`$ and $`\varphi^\circ_\infty(x-y)=\exp(-\sum_i|x_i-y_i|^2/2)`$.

The identity holds pointwise, not almost everywhere. The space is a complex vector space under pointwise operations. It is meant to carry the $`L^1(\mu_\iota)`$ norm; this definition concerns only the underlying space.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L19-L19)

```lean
/-- The Fock space: integrable functions c on ℂ^ι with c(x) = ∫ c(y)β(y,x)e(x−y) dy, e the
Gaussian exp(−|x|²/2), under the L¹ norm. -/
abbrev fockSpace ε := Model (@realHeis ι _ ε)
```
