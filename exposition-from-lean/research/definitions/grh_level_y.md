---
type: definition
title: "Congruence level for the index set Y_j"
status: draft
depends_on: [grh_level_of_2, grh_data_y, grh_data_level_places, grh_data_tame_char, grh_bessel_index, grh_data_shape, grh_chosen_place, grh_data_chosen]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.levelY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "30-30"
  statement_hash: "7c7472c242eb"
  proof_hash: "62df56277a75"
uses_definitions: []
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$, a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$ with finite place set $`Q`$, and $`j\in\mathbb N`$, we write $`K^Y_{\vartheta,j}`$ for the subgroup of $`G_f(E,I_j)`$ consisting of the elements of the lattice stabiliser $`K_f(E,I_j)`$ whose reduction is the identity at every chosen place and every place of $`Q`$. Here $`E`$ is the CM field of $`D`$ and $`I_j`$ is the [basis index set](grh_data_y.md) of $`Y_j`$.

Precisely, the index sets are given by
```math
I_0=I_{\mathrm{Bessel}},\qquad
I_{k+1}=I_k\sqcup\{0,\ldots,5r-1\},
```
where $`I_{\mathrm{Bessel}}`$ is the [Bessel basis index set](grh_bessel_index.md) of the [shape](grh_data_shape.md) of $`D`$ and $`r`$ is the row rank. Let
```math
I=\left(\coprod_{i\in\{0,1\}} \mathcal P_i\right)\sqcup Q,
\qquad
\mathbf w:I\longrightarrow\Sigma_f
```
be the place family on the [chosen places](grh_chosen_place.md) $`\mathcal P_i`$ above $`g_i`$ and the places of $`Q`$, with values in the finite places $`\Sigma_f`$ of $`E`$. It sends a chosen index $`(i,w)`$ to its [underlying place](grh_data_chosen.md) $`w`$ and a member $`q`$ of $`Q`$ to $`q`$; this is the family of [level places](grh_data_level_places.md) $`\mathsf P_\vartheta`$. Write
```math
\mathrm{red}_{\mathbf w}:K_f(E,I_j)\longrightarrow
\prod_{a\in I}\mathrm{GL}_{I_j}(k_{\mathbf w(a)}),
\qquad
\mathrm{red}_{\mathbf w}(k)=\bigl(\mathrm{red}_{\mathbf w(a)}(k)\bigr)_{a\in I},
```
for the simultaneous reduction at this family, where $`\mathrm{red}_w`$ is reduction modulo $`w`$ and $`k_w`$ is the residue field at $`w`$. The definition is
```math
K^Y_{\vartheta,j}
=\mathrm{red}_{\mathbf w}^{-1}(\{1\})
=\left\{k\in K_f(E,I_j):\ \forall a\in I,\ \mathrm{red}_{\mathbf w(a)}(k)=1\right\},
```
viewed inside $`G_f(E,I_j)`$. Here $`\{1\}`$ is the trivial subgroup of the product group; each component identity is the identity matrix. If $`I`$ is empty, the reduction condition is vacuous and this subgroup is all of $`K_f(E,I_j)`$ viewed inside $`G_f(E,I_j)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L30-L30)

```lean
abbrev Data.levelY := levelOf (n := D.Y j) (D.levelPlaces ϑ).placeAt ⊥
```
