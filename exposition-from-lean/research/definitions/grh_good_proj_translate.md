---
type: definition
title: "Translated good-component map on principal forms"
status: draft
depends_on: [grh_data_g, grh_principal_rep, grh_space_y, grh_data_e0, grh_data_2, grh_chosen_place, grh_data_chosen, grh_principal_forms, grh_row_index, grh_bessel_index, grh_data_shape, grh_good_tuple_families]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.goodProjTranslate"
  module: "New.Seesaw.BesselGeneric"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/BesselGeneric.lean"
  lines: "32-33"
  statement_hash: "e5631500c58a"
  proof_hash: "36dfc3fbd2f6"
uses_definitions: []
---

## Statement

For parameters $`P`$, an [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and each $`s\in\mathsf G`$, this definition translates a principal form on $`Y_0`$ by $`s`$, applies the operator associated with $`e_0`$, and multiplies by the cardinality of $`\mathsf G`$, with values in the range of that operator.

Set
```math
\mathsf G=\prod_{(i,w):\,w\in\mathcal P_i}\mathrm{GL}_{I_Y}\bigl(k_w\bigr),\qquad
Y_0=Y_j\ (j=0),\qquad
H=\mathcal F_D(Y_0),
```
where $`\mathsf G`$ is the [product of general linear groups at the chosen finite places](grh_data_g.md), indexed by the pairs $`(i,w)`$ with $`w`$ in the set $`\mathcal P_i`$ of [chosen places above](grh_chosen_place.md) $`g_i`$ (each pair having [underlying place](grh_data_chosen.md) $`w`$), $`Y_j`$ is the [chosen adelically framed space](grh_space_y.md), and $`H`$ is the space of [forms fixed by the principal level at the chosen places](grh_principal_forms.md). Here $`I_Y=I_{\mathrm{Bessel}}`$ is the set of [row indices](grh_row_index.md), the [Bessel basis index set](grh_bessel_index.md) of the [shape](grh_data_shape.md) of $`D`$, and $`k_w`$ is the residue field of the valuation ring $`\mathcal O_w`$. Let $`\rho=\rho_{D,Y_0}:\mathsf G\to\mathrm{End}_{\mathbb C}(H)`$ be the given [residue-group representation](grh_principal_rep.md), and let $`\widetilde\rho:\mathbb C[\mathsf G]\to\mathrm{End}_{\mathbb C}(H)`$ be its algebra-linear extension. Define
```math
e_0=\sum_{\mathbf c\in \mathcal T^{\mathrm{good}}}e_{\mathbf c},\qquad
\Pi=\widetilde\rho(e_0),\qquad
R=\mathrm{im}(\Pi)\subseteq H,
```
where $`e_0`$ is the [element associated with good polynomial families](grh_data_e0.md), $`\mathcal T^{\mathrm{good}}`$ is the set of [good tuple families](grh_good_tuple_families.md), and $`e_{\mathbf c}`$ is the tuple idempotent of $`\mathbf c`$ for the row indices $`I_Y`$.
Then, for every $`s\in\mathsf G`$, we write $`T_s`$ for the translated good-component map
```math
T_s:H\longrightarrow_{\mathbb C}R,\qquad
v\longmapsto \bigl(\#\mathsf G\bigr)\,\Pi(\rho(s)v).
```
The output is regarded as an element of the subspace $`R`$: the codomain of $`\Pi`$ is restricted to its range, and scalar multiplication takes place in that subspace. The space $`Y_0`$ is the fixed witness chosen at $`j=0`$ from the [existence of a Hermitian space](../assets/grh_exists_space_y.md) for $`Y_j`$ with a prescribed finite adelic frame. The convention for $`\#\mathsf G`$ is the number of elements when $`\mathsf G`$ is finite and $`0`$ when $`\mathsf G`$ is infinite; $`\#\mathsf G`$ is viewed in $`\mathbb C`$. No additional filling or fitting hypothesis occurs in this definition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/BesselGeneric.lean#L32-L33)

```lean
noncomputable abbrev Data.goodProjTranslate s := (Nat.card D.G : ℂ) •
    ((D.principalRep (D.spaceY 0)).asAlgebraHom D.e₀).rangeRestrict ∘ₗ D.principalRep _ s
```
