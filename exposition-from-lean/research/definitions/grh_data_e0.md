---
type: definition
title: "The element e₀ associated with good polynomial families"
status: draft
depends_on: [grh_good_tuple_families, grh_row_index, grh_parameters_2, grh_data_2, grh_data_g, grh_bessel_index, grh_data_shape, grh_chosen_place, grh_data_chosen, grh_is_primitive_label, grh_good_tuples, grh_label_char, grh_faithful_char]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.e₀"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "314-314"
  statement_hash: "c66db0af4a5a"
  proof_hash: "210dc36f81c9"
uses_definitions: [grh_tuple_idem]
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$, we write $`e_0`$ for the element of the complex group algebra of the [product](grh_data_g.md) $`\mathsf G`$ of general linear groups at the chosen places obtained by summing the tensor products of label elements over polynomial families that form a good tuple in each chosen-place family.

Put $`R=I_Y`$, the set of [row indices](grh_row_index.md), which is the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ of the [shape](grh_data_shape.md) $`\mathrm{shape}`$ of $`D`$; put $`r=|R|`$, $`M=(N_0d)^{s+6}`$, and
```math
I=\bigsqcup_{i}\mathcal P_i,\qquad
k_x=k_w\ \text{ for }x=(i,w)\in I,\qquad
\mathsf G=\prod_{x\in I}\mathrm{GL}_R(k_x).
```
Here the disjoint union defining $`I`$ runs over the indices $`i\in\{0,1\}`$ of the sets $`\mathcal P_i`$ of [chosen places above](grh_chosen_place.md) $`g_i`$, $`(i,w)\mapsto w`$ is the [projection to the underlying finite place](grh_data_chosen.md), and $`k_w`$ is the residue field at $`w`$. Let $`\mathcal C`$ be the finite set of families $`c\in\prod_{x\in I}k_x[X]`$ satisfying, for every $`i`$, the following conditions: each $`c_{(i,w)}`$ is monic of degree $`r`$, and
```math
\left(\forall w\in \mathcal P_i,\quad
c_{(i,w)}\text{ is a label of degree }r\ \land\
\forall a\in k_{(i,w)},\quad a^M=1\ \Longrightarrow\ c_{(i,w)}(a)\ne0\right)
\ \land\
\left(\exists w\in \mathcal P_i,\quad
c_{(i,w)}\text{ is a primitive label of degree }r\right).
```
The labels of degree $`r`$ and [primitive labels](grh_is_primitive_label.md) are those used in the definition of the [good tuples](grh_good_tuples.md) $`\mathrm{Lab}^{\mathrm{good}}_{r,M}`$; thus $`\mathcal C=\mathcal T^{\mathrm{good}}`$, the [good polynomial families](grh_good_tuple_families.md), with the curried families identified with families on $`I`$ by uncurrying. The exact definition is
```math
e_0=\sum_{c\in\mathcal C}
\bigotimes_{x\in I}e_{c_x}
\in\mathbb C[\mathsf G],
```
where $`e_{c_x}\in\mathbb C[\mathrm{GL}_R(k_x)]`$ is the label idempotent of $`c_x`$ and $`\bigotimes`$ is the tensor product of group-algebra elements. Explicitly, writing $`[g]u`$ for the coefficient of $`g`$ in a group-algebra element $`u`$, the tensor convention is
```math
[g]\bigotimes_{x\in I}u_x
=\prod_{x\in I}[g_x]u_x.
```
For $`c_x\in k_x[X]`$, let $`\Xi_{c_x}`$ be the [label character](grh_label_char.md) of $`c_x`$ formed with the [chosen faithful character](grh_faithful_char.md) $`\omega_{k_x}`$, and let $`h\mapsto\Xi_{c_x}(h)`$ be its evaluation on $`\mathrm{GL}_R(k_x)`$. The label-element convention is
```math
[h]e_{c_x}=
\begin{cases}
\displaystyle\frac{\Xi_{c_x}(1)}{|\mathrm{GL}_R(k_x)|}\,\overline{\Xi_{c_x}(h)},&c_x\text{ is a label of degree }r,\\
0,&\text{otherwise}.
\end{cases}
```
An empty sum is zero and an empty product is one.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L314-L314)

```lean
def e₀ := ∑ c ∈ D.goodTupleFamilies, tupleIdem D.RowIndex c
```
