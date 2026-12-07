---
type: definition
title: "Endomorphism associated with a tuple of labels"
status: draft
depends_on: [grh_aux_pair_2, grh_form_v, grh_form_action, grh_chosen_gl, grh_label_char, grh_faithful_char, grh_is_apt, grh_data_2, grh_data_e, grh_label_idem, grh_level_places, grh_parameters_2, grh_pi_tensor_elem]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "tupleProj"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "104-104"
  statement_hash: "2801c71292df"
  proof_hash: "8b38248a8a37"
uses_definitions: [grh_group_alg_action, grh_tuple_idem]
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$ with attached CM field $`E`$. Let $`r,n`$ be finite index sets and $`O`$ an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. Let $`c=(c_i)_{i\in I_{\mathrm{ch}}}`$ be a family with $`c_i\in k_i[X]`$, where $`i`$ ranges over the index set $`I_{\mathrm{ch}}`$ of the chosen places of $`O`$ and $`k_i=k_{w^{\mathrm{ch}}_i}`$ is the residue field at the chosen place $`w^{\mathrm{ch}}_i`$. We write $`e_c^O`$ for the complex-linear endomorphism of the space $`\mathcal F_V`$ of [algebraic forms at auxiliary level](grh_form_v.md) of $`O`$ obtained by applying the group-algebra action to the tensor element attached to $`c`$.

Let $`\rho_O`$ be the [determinant-twisted right translation](grh_form_action.md) of $`\mathcal G^{\mathrm{ch}}_{O,r}`$ on $`\mathcal F_V`$, where $`\mathcal G^{\mathrm{ch}}_{O,r}`$ is the [product of general linear groups at the chosen places](grh_chosen_gl.md) of the level places of $`O`$, and let
```math
\rho_O:\mathbb C[\mathcal G^{\mathrm{ch}}_{O,r}]\longrightarrow\mathrm{End}_{\mathbb C}(\mathcal F_V)
```
also denote its linear extension to the group algebra, the group algebra action. Then the exact definition is
```math
e_c^O
=\rho_O\!\left(\bigotimes_{i\in I_{\mathrm{ch}}}e_{c_i}\right).
```
Here the tensor product of group-algebra elements $`\bigotimes_i x_i`$ is the element whose coefficient at a group tuple $`(g_i)_i`$ is the product of the coefficients of the $`x_i`$ at $`g_i`$; for the family of label idempotents it is the tuple idempotent $`e_{\mathbf c}`$. More explicitly, put $`G_i=\mathrm{GL}_r(k_i)`$ and let
```math
\Xi_i=\Xi_{c_i}\colon G_i\to\mathbb C,\qquad g\mapsto\Xi_{c_i}(g),
```
be the [label character](grh_label_char.md) of $`c_i`$ for the [chosen faithful multiplicative character](grh_faithful_char.md) $`\omega_{k_i}`$ of $`\overline{k_i}`$, evaluated on invertible matrices. The label idempotent $`e_{c_i}\in\mathbb C[G_i]`$ is defined by
```math
e_{c_i}=
\begin{cases}
\displaystyle\sum_{g\in G_i}\frac{\Xi_i(1)}{|G_i|}\,\overline{\Xi_i(g)}\,[g],
&c_i\text{ is a label of degree }|r|,\\
0,&\text{otherwise}.
\end{cases}
```
Thus the tensor element has coefficient $`\prod_i e_{c_i}(g_i)`$ at $`(g_i)_i`$. Cardinalities in complex coefficients are viewed as complex numbers, and an empty product is $`1`$. No hypothesis that the $`c_i`$ are labels, or that $`O`$ and $`c`$ are [apt](grh_is_apt.md), is required to define this endomorphism; the displayed zero branch applies to polynomials that are not labels of degree $`|r|`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L104-L104)

```lean
abbrev tupleProj := O.groupAlgAction (tupleIdem r c)
```
