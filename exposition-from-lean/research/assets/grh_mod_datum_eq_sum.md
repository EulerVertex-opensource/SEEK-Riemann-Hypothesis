---
type: lemma
title: "Expansion of the modular datum in point masses"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_data, grh_mod_datum, grh_space_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modDatum_eq_sum"
  module: "Lib.Weil.DualPair.ModularDataDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ModularDataDecay.lean"
  lines: "52-54"
  statement_hash: "ee808ffa8607"
  proof_hash: "9b05a7dac27d"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its complex conjugate. Let $`n,n'`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$, and let $`S`$ and $`T`$ be Hermitian spaces with adelic frames of types $`(n,s)`$ and $`(n',s')`$, respectively. The frames put the Gram matrices in the forms $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ at every infinite place and in identity form at the finite places. Assume $`E`$ is equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$.

Set $`R=\mathcal O_E/\mathfrak m`$ and $`X=\mathrm{Mat}_{n'\times n}(R)`$. Let $`I=V_E^\infty\times(n'\times n)`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and let $`D`$ be the diagonal matrix on $`\mathbb C^I`$ with diagonal entry $`s'(i)s(j)`$ at $`(w,(i,j))`$. The real vacuum model consists of the complex-valued functions on $`\mathbb C^I`$ that are integrable for $`\mu=\pi^{-|I|}\,d\mathrm{vol}`$ and satisfy, for every $`a\in\mathbb C^I`$,

```math
v(a)=\int_{\mathbb C^I}v(b)\,\beta(b,a)\,e^{-\|a-b\|^2/2}\,d\mu(b),
```

where $`\mathrm{vol}`$ is Lebesgue measure, the norm is Euclidean, and $`\beta(a,b)=\exp((b^*Da-a^*Db)/2)`$.

For every function $`\Psi:X\to\mathbb C`$ and every $`v`$ in this real vacuum model, the following equality holds in the adelic vacuum model $`\mathcal S(\mathrm{Hom}(S,T))`$, where $`\mathrm{Hom}(S,T)`$ is the [Hom space](../definitions/grh_space_hom.md). Here $`v\otimes\Psi\otimes\varphi^\circ`$ is the [modulus datum](../definitions/grh_mod_datum.md) for $`S`$, $`T`$ and $`\mathfrak m`$, $`\delta_x:X\to\mathbb C`$ takes the value $`1`$ at $`x`$ and $`0`$ elsewhere, and $`\cdot`$ denotes complex scalar multiplication.

```math
v\otimes\Psi\otimes\varphi^\circ
=\sum_{x\in X}\Psi(x)\cdot\bigl(v\otimes\delta_x\otimes\varphi^\circ\bigr).
```

## Proof

Since $`X`$ is finite, $`\Psi=\sum_{x\in X}\Psi(x)\,\delta_x`$. The modulus datum is complex-linear in $`\Psi`$, being the composite of precomposition with a reindexing, inflation, the naming map, evaluation at the vacuum and the integrated archimedean action, all of which are linear.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ModularDataDecay.lean#L52-L54)

```lean
lemma modDatum_eq_sum [WeilData E] Ψ v : modDatum S T 𝔪 Ψ v = ∑ x,
  Ψ x • modDatum S T 𝔪 (Pi.single x 1) v := by nth_rw 1 [pi_eq_sum_univ' Ψ]; simp [-Pi.single_apply,
  modDatum, comp_def, ← Finset.sum_fn, ← Pi.smul_def, -smul_eq_mul]
```
