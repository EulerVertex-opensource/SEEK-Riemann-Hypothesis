---
type: lemma
title: "Real-integrand formula for the weighted Fock norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weighted_norm, grh_real_measure, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedNorm_eq"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "31-32"
  statement_hash: "d10ae73215ce"
  proof_hash: "f4ad959397ce"
---

## Statement

Let $`\iota`$ be a finite index set, let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$, let $`N\in\mathbb N`$, and let $`v\in\mathcal F_\varepsilon`$, the [Fock space](../definitions/grh_fock_space.md). Write $`\mu_\iota=\pi^{-|\iota|}\mathrm{vol}`$ for the [normalized Lebesgue measure](../definitions/grh_real_measure.md) on $`\mathbb C^\iota`$. The Fock space consists of $`\mu_\iota`$-integrable functions $`v\colon\mathbb C^\iota\to\mathbb C`$ satisfying the pointwise reproducing identity

```math
v(x)=\int_{\mathbb C^\iota}v(y)\,\beta_\varepsilon(y,x)e(x-y)\,d\mu_\iota(y)\qquad(x\in\mathbb C^\iota),
```

where $`e(z)=\exp(-\tfrac12\sum_{i\in\iota}|z_i|^2)`$ and $`\beta_\varepsilon(a,b)=\exp\bigl(\tfrac12\sum_{i\in\iota}\varepsilon_i(\overline{b_i}a_i-\overline{a_i}b_i)\bigr)`$. Then the [weighted norm](../definitions/grh_weighted_norm.md) satisfies

```math
\|v\|_{(N)}=\int_{\mathbb C^\iota}^{-}\max\!\left((1+\|y\|_\infty)^N|v(y)|,\,0\right)\,d\mu_\iota(y).
```

Here $`\|y\|_\infty`$ is the supremum norm, with value $`0`$ on the empty tuple, and a real number $`r`$ enters the integrand as $`\max(r,0)\in[0,\infty]`$. The integral is the extended nonnegative Lebesgue integral and may take the value $`+\infty`$.

## Proof

This is the definition of the weighted norm: at each $`y`$ the integrand $`(1+\|y\|_\infty)^N|v(y)|`$ is a finite nonnegative real, which equals its positive part, and the inclusion of the nonnegative reals into $`[0,\infty]`$ preserves sums, products and powers.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L31-L32)

```lean
lemma weightedNorm_eq : weightedNorm N v = ∫⁻ y, .ofReal ((1 + ‖y‖) ^ N * ‖v y‖) ∂realMeasure
  ι := by simp (disch := bound) [weightedNorm, ofReal_add]
```
