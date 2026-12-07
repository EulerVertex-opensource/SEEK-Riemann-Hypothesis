---
type: lemma
title: "Positive definiteness of the link metric at every infinite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_link_metric, grh_middle_index, grh_rat_middle, grh_middle_gram, grh_z_form_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.linkMetric_posDef"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "106-108"
  statement_hash: "98efbbe909d3"
  proof_hash: "6b677a22a9da"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, so that each infinite place $`w`$ has a chosen complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing it. Let $`\mathfrak s`$ be a shape and let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$. Write $`N`$ for the prime parameter of $`S`$, $`J=I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$ for the [middle index set](../definitions/grh_middle_index.md) of $`\mathfrak s`$, and $`I=J\sqcup J`$. Let $`T=T_{S,E}=\mathrm{diag}(I_\kappa,-N)`$ be the [standard middle Gram matrix](../definitions/grh_rat_middle.md) and let $`L=\mathrm{diag}(T_{z\bullet},T_{z\bullet})`$ be the two-row block diagonal matrix with the $`z`$-row of $`T`$ in each diagonal block. The [link metric](../definitions/grh_link_metric.md) is the matrix $`Q_1`$ over $`E`$ indexed by $`I`$ given by

```math
Q_1=\tfrac12\mathrm{diag}(T,T)+N^{-1}L^*L,
```

where $`L^*`$ denotes the conjugate transpose over $`E`$. For every infinite place $`w`$ of $`E`$, the complex matrix obtained by applying $`\Phi_w`$ entrywise to $`Q_1`$ is positive definite.

## Proof

Fix an infinite place $`w`$ and label the two copies of $`J`$ by $`a=1,2`$. By the definition of the [middle Gram matrix](../definitions/grh_middle_gram.md) $`T_N=\mathrm{diag}(I_\kappa,-N)`$, $`T_{z,z}=-N`$ and $`T_{z,i}=0`$ for every $`i\in\kappa`$. Thus row $`a`$ of $`L`$, by the definition of the [doubled](../definitions/grh_z_form_pair.md) $`z`$-row, has its only nonzero entry $`-N`$ in column $`(a,z)`$. In the entry formula

```math
(L^*L)_{i,j}=\sum_{a=1}^2\overline{L_{a,i}}\,L_{a,j},
```

with conjugation taken in $`E`$, a summand vanishes unless $`i=j=(a,z)`$. Conjugation fixes $`-N`$, so $`L^*L`$ is diagonal with entry $`N^2`$ at each $`(a,z)`$ and zero at each $`(a,i)`$ with $`i\in\kappa`$. Since the filling datum requires $`N`$ to be prime, $`N`$ is a positive natural number. Its image in $`E`$ is nonzero because $`E`$ has characteristic zero. Consequently $`N^{-1}N^2=N`$ in $`E`$. Substitution in the formula for $`Q_1`$ gives diagonal entries $`1/2`$ on each copy of $`\kappa`$ and $`-N/2+N=N/2`$ at each $`(a,z)`$.

The embedding $`\Phi_w`$ fixes rational scalars, so the entrywise image $`\Phi_w(Q_1)`$ has the same diagonal entries in $`\mathbb C`$. These entries are real, which makes the matrix Hermitian. For any $`x\in\mathbb C^I`$, its quadratic form is

```math
x^*\Phi_w(Q_1)x
=\frac12\sum_{a=1}^2\sum_{i\in\kappa}|x_{a,i}|^2
 +\frac N2\sum_{a=1}^2|x_{a,z}|^2.
```

Both coefficients are strictly positive. If $`x\ne0`$, at least one squared modulus is strictly positive and all the others are nonnegative. The quadratic form is therefore strictly positive on every nonzero vector, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L106-L108)

```lean
lemma linkMetric_posDef w : (S.linkMetric.map (Φ w)).PosDef :=
  (by simp [linkMetric, middleGram, IsDiag, Pairwise] :
  S.linkMetric.IsDiag).diagonal_diag ▸ by simp [linkMetric, middleGram, map_ofNat, field, Ne.pos]
```
