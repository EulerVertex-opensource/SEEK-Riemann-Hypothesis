---
type: lemma
title: "The zeroth weighted Fock norm equals the extended L¹ norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weighted_norm, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedNorm_zero"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "25-26"
  statement_hash: "80eb1dfa4bca"
  proof_hash: "6064a952dd86"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$. On $`W=\mathbb C^\iota`$, let $`\mu=\pi^{-\#\iota}\mathrm{vol}`$, where $`\mathrm{vol}`$ is Lebesgue measure. Set $`e(z)=\exp(-\tfrac12\sum_{j\in\iota}|z_j|^2)`$ and define the bicharacter by
```math
\beta_\varepsilon(x,y)=\exp\!\left(\frac12\sum_{j\in\iota}\varepsilon_j(\overline{y_j}x_j-\overline{x_j}y_j)\right).
```
Let $`v\in\mathcal F_\varepsilon`$, the [Fock space](../definitions/grh_fock_space.md), meaning that $`v\colon W\to\mathbb C`$ is $`\mu`$-integrable and satisfies
```math
v(x)=\int_W v(y)\beta_\varepsilon(y,x)e(x-y)\,d\mu(y)\qquad\text{for every }x\in W.
```
For $`N\in\mathbb N`$ the [weighted norm](../definitions/grh_weighted_norm.md) is
```math
\|v\|_{(N)}=\int_W (1+\|y\|_\infty)^N|v(y)|\,d\mu(y)\in[0,\infty],
```
where $`\|\cdot\|_\infty`$ is the coordinate sup norm, with value zero on the empty product. Then $`\|v\|_{(0)}=\|v\|_e`$, where $`\|v\|_e`$ is the Fock space norm induced by $`L^1(W,\mu)`$, viewed in $`[0,\infty]`$.

## Proof

For $`N=0`$ the weight $`(1+\|y\|_\infty)^0`$ is $`1`$, so $`\|v\|_{(0)}=\int_W|v|\,d\mu`$, which is the $`L^1(W,\mu)`$ norm of $`v`$ viewed in $`[0,\infty]`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L25-L26)

```lean
lemma weightedNorm_zero : weightedNorm 0 v = ‖v‖ₑ := by simpa [weightedNorm] using!
  v.2.1.enorm_toL1.symm
```
