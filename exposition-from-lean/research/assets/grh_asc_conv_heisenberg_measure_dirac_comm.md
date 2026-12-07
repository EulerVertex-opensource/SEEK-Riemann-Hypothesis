---
type: lemma
title: "Dirac measures at floor subgroup elements commute with the ascending Heisenberg convolution"
status: draft
source:
  kind: note
depends_on: [grh_dirac_mconv_heisenberg_measure_comm]
uses_definitions: [grh_asc_conv, grh_heisenberg_measure, grh_place_2, grh_split_gram, grh_heisenberg_elem, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ascConv_heisenbergMeasure_dirac_comm"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "447-449"
  statement_hash: "5b41564b3d11"
  proof_hash: "f2198cde811b"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{z\}`$. Put $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ and let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) on $`I`$ with middle block $`T`$ and identity blocks pairing the two copies of $`\{0,\ldots,\varrho-1\}`$. Write $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ denotes conjugate transpose. Fix $`j\in\mathbb N`$ and assume that $`J_T`$ is Hermitian and invertible.

For each $`l\in\mathbb N`$, let $`H_l`$ be the subgroup of $`U(J_T)`$ consisting of matrices whose columns with index of floor strictly less than $`l`$ agree with those of the identity matrix. The paired indices $`e_{a+1},e^*_{a+1}`$ have floor $`a`$ for $`0\le a<\varrho`$, the index $`z`$ has floor $`\varrho`$, and the indices in $`\kappa`$ have floor $`\varrho+1`$.

Let $`\eta_l`$ be the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) on $`U(J_T)`$. For $`l<\varrho`$, this is the pushforward under the [Heisenberg element](../definitions/grh_heisenberg_elem.md) map $`\nu_l`$ at floor $`l`$ of the product of volume on $`A^{\{i\in I:\,l+1\le\mathrm{fl}(i)\}}`$, for the [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$, and $`P`$'s skew measure $`\mathrm{vol}_{A^-}`$ on $`\{\beta\in A:\bar\beta=-\beta\}`$. For $`l\ge\varrho`$, it is $`\delta_1`$. With $`*`$ denoting measure convolution on $`U(J_T)`$, define $`C_0=\delta_1`$ and $`C_{l+1}=C_l*\eta_l`$, so that $`C_j=\eta_0\ast_m\cdots\ast_m\eta_{j-1}`$ is the [ascending convolution](../definitions/grh_asc_conv.md). Then for every $`s\in U(J_T)`$ with $`s\in H_j`$,

```math
\delta_s*C_j=C_j*\delta_s.
```

## Proof

Induct on $`j`$, for all $`s\in H_j`$; convolution of these s-finite measures is associative. The case $`j=0`$ holds because $`C_0=\delta_1`$. For $`s\in H_{j+1}\subseteq H_j`$, the induction hypothesis and the commutation $`\delta_s\ast_m\eta_j=\eta_j\ast_m\delta_s`$ of Dirac measures from the next floor subgroup with the Heisenberg measure give

```math
\delta_s*C_{j+1}=(\delta_s*C_j)*\eta_j=C_j*(\delta_s*\eta_j)=C_j*\eta_j*\delta_s=C_{j+1}*\delta_s.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L447-L449)

```lean
lemma ascConv_heisenbergMeasure_dirac_comm : ∀ s ∈ T.GT j, dirac s ∗ₘ ascConv heisenbergMeasure j =
  ascConv heisenbergMeasure j ∗ₘ dirac s := j.rec (by simp [ascConv]) (by grind [ascConv,
  _=_ mconv_assoc, dirac_mconv_heisenbergMeasure_comm])
```
