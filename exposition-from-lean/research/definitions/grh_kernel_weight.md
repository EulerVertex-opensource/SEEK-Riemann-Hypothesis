---
type: definition
title: "The kernel staircase weight at an infinite place"
status: draft
depends_on: [grh_signs_w, grh_basis_number, grh_data_k, grh_pos_rank, grh_row_index, grh_staircase_weight, grh_parameters_2, grh_data_2, grh_data_t, grh_lift_index, grh_formalization_conventions, grh_space_w, grh_data_tame_char, grh_data_e, grh_aux_pair]
uses_definitions: [grh_signs_w, grh_staircase_weight, grh_data_e, grh_aux_pair]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.kernelWeight"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "51-52"
  statement_hash: "7c4e1b692ac7"
  proof_hash: "d113aa1fa453"
---

## Statement

Fix [parameters](grh_parameters_2.md) $`P`$ and an [admissible datum](grh_data_2.md) $`D`$ for $`P`$. Write $`m=m_D`$ for the number of theta lifts, $`r=r_D`$ for the row rank, and $`s_D`$ for the exponent of $`D`$. Put $`t=5r`$ [↗](grh_data_t.md) and write $`E_D=E(P,s_D)`$ for the [CM field attached](grh_data_e.md) to $`D`$. For each [lift index](grh_lift_index.md) $`j`$ with $`1\le j\le m`$ and each infinite place $`\tau`$ of $`E_D`$, the kernel weight is an integer-valued function on the [row index set](grh_row_index.md) $`R=I_{Y_0}`$, the basis index set of $`Y_0`$.

Set $`S=R\sqcup\{0,\ldots,q-1\}`$, where $`q=\max\{t-9m-1-r,0\}`$ by item 7 of the [total-function conventions](grh_formalization_conventions.md). The second summand is empty when $`q=0`$. Put $`N=|S|`$. For $`i\in R`$, let $`b(i)\in\{0,\ldots,r-1\}`$ be its [basis number](grh_basis_number.md). Write $`k_D^{\mathrm{col}}`$ for the [column rank](grh_data_k.md) of $`D`$. The [sign](grh_signs_w.md) $`\varepsilon_j(i)`$ of $`W_j`$ [↗](grh_space_w.md) is $`-1`$ if the [positive rank](grh_pos_rank.md) $`k_D^{\mathrm{col}}+j-1`$ is at most $`b(i)`$ and $`+1`$ otherwise. Let $`A_j`$ be the [auxiliary pair](grh_aux_pair.md) at index $`j`$ and the trivial [tame character](grh_data_tame_char.md). The trivial automorphic character has weight zero and trivial tame part, which is supported on the empty set. The empty set is disjoint from its conjugate and its product of place norms is $`1`$, so the tame support and coprimality conditions hold. Its source order label $`o_j(i)`$ is $`b(i)`$ on positive rows and $`r-1-b(i)`$ on negative rows.

For each $`h\in\mathbb N`$, set $`k_{j,\tau}(-1,h)=k^-_{A_j}(\tau,h)`$, the negative column-count function of $`A_j`$ at $`\tau`$ and height $`h`$, and set $`k_{j,\tau}(+1,h)=0`$. Then the kernel [staircase weight](grh_staircase_weight.md) at $`i\in R`$ is

```math
\mathrm{kernel\,weight}_D(j,\tau)(i)
= j-\left\lfloor\frac{m}{2}\right\rfloor
  +N\,\mathbf{1}_{\{\varepsilon_j(i)=-1\}}
  -\varepsilon_j(i)\sum_{\substack{h\in\mathbb N\\o_j(i)< h< N}} k_{j,\tau}(\varepsilon_j(i),h).
```

The shift and the weight arithmetic are in $`\mathbb Z`$. The sum excludes both endpoints and is zero when the index set is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L51-L52)

```lean
/-- The weight `staircaseWeight` at τ for the pair (W_j, V°), with the diagram k⁻ of
`Data.untwistedAuxPair` in the negative letters, none in the positive ones, and shift j − m/2. -/
noncomputable def kernelWeight τ := staircaseWeight D.SmallIndex (D.signsW j)
  (untwistedAuxPair j).ord (Pi.single (-1) ((untwistedAuxPair j).colsMinus τ)) (-(D.m / 2 - j))
```
