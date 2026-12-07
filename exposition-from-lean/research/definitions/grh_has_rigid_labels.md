---
type: definition
title: "Rigidity of primitive labels in Hecke eigenspaces"
status: draft
depends_on: [grh_data_2, grh_space_2, grh_data_e, grh_row_index, grh_occurring_labels, grh_std_form_2, grh_hecke_operator, grh_principal_forms, grh_type_kernel, grh_label_char, grh_faithful_char, grh_principal_rep, grh_is_primitive_label]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.HasRigidLabels"
  module: "New.Trace.LabelRigidity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/LabelRigidity.lean"
  lines: "29-30"
  statement_hash: "717e16ae9033"
  proof_hash: "aa9b088ed79c"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field](grh_data_e.md) of $`D`$, with its prescribed CM type, and let $`I_Y`$ be the finite [row index set](grh_row_index.md). Put $`r=|I_Y|`$. Fix a sign function $`\varepsilon:I_Y\to\mathbb Z^\times=\{\pm1\}`$ and a [Hermitian space with an adelic point](grh_space_2.md) $`V`$ over $`E`$ on $`I_Y`$ with signs $`\varepsilon`$. Its data are a matrix $`J\in\mathrm{Mat}_{I_Y}(E)`$ and an adelic point $`A\in\mathrm{GL}_{I_Y}(\mathbb A_E)`$ satisfying $`A^*J_{\mathbb A_E}A=J_{\varepsilon,\mathbb A}`$. Here $`J_{\mathbb A_E}`$ is the entrywise adelic image of $`J`$, and the [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity at every finite place.

Let $`X_D`$ be the set of pairs $`x=(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place of $`E`$ whose prime ideal contains both $`g_i`$ and the complex conjugate of the image of $`\pi_G`$ in $`\mathcal O_E`$. For $`x=(i,w)`$, write $`k_x`$ for the residue field of the ring of integers of the completion $`E_w`$.

For any function $`p:\Sigma_f\times\mathbb N\to\mathbb C`$, where $`\Sigma_f`$ is the set of finite places of $`E`$, let $`M_p`$ be the intersection, over all $`(w,j)\in\Sigma_f\times\mathbb N`$, of the eigenspaces with eigenvalue $`p(w,j)`$ of the [Hecke operator](grh_hecke_operator.md) $`T_{w,j}`$ acting on forms on $`V`$. The ambient space is $`\mathcal F_D(V)`$, the [principal-level subspace](grh_principal_forms.md) of forms on $`V`$ of archimedean type $`e_{l_W,\varepsilon}`$, the [type kernel](grh_type_kernel.md) of the doubled row parameter $`l_W`$ with signs $`\varepsilon`$. There is no requirement that $`M_p`$ contain a nonzero form.

For $`x\in X_D`$ and $`c\in k_x[T]`$, let $`e_c\in\mathbb C[\mathrm{GL}_{I_Y}(k_x)]`$ denote the label idempotent. If $`c`$ is a label of degree $`r`$, then, with $`G_x=\mathrm{GL}_{I_Y}(k_x)`$,

```math
e_c=\sum_{g\in G_x}\frac{\Xi_c(1)}{|G_x|}\,\overline{\Xi_c(g)}\,[g],
```

where $`\Xi_c`$ is the evaluation on $`G_x`$ of the [label character](grh_label_char.md) of $`c`$ built from the [chosen faithful character](grh_faithful_char.md) $`\omega_{k_x}`$. Otherwise $`e_c=0`$. Let $`T_{x,c}`$ be the action of $`e_c`$ on the principal-level forms obtained by inserting $`G_x`$ in the $`x`$-coordinate of $`\prod_{z\in X_D}\mathrm{GL}_{I_Y}(k_z)`$, with the identity in every other coordinate, and extending the [residue-group representation](grh_principal_rep.md) $`\rho_{D,V}`$ linearly to the group algebra. Define

```math
L_{p,x}=\left\{c\in k_x[T]:c\ \text{is a primitive label of degree }r\ \text{and}\ \exists y\in M_p,\ T_{x,c}y\ne0\right\}.
```

Here $`c`$ is a [primitive label of degree](grh_is_primitive_label.md) $`r`$ when it is a label of degree $`r`$, is irreducible, and has a root in the algebraic closure of $`k_x`$ of multiplicative order $`|k_x|^r-1`$. Thus $`L_{p,x}`$ is the set $`\mathrm{Lab}_x(V,p)`$ of [primitive labels occurring in the common Hecke eigenspace](grh_occurring_labels.md) at $`x`$.

We say that $`V`$ has rigid labels (for $`D`$) when, for every such function $`p`$ and every $`x\in X_D`$, the set $`L_{p,x}`$ has at most one element. In particular, an empty $`L_{p,x}`$ satisfies the condition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/LabelRigidity.lean#L29-L30)

```lean
/-- For every eigensystem p and every chosen place x over g, at most one primitive label occurs
at x in the p-part of the forms on V (`Data.occurringLabels`). -/
abbrev Data.HasRigidLabels {P} (D : Data P) {s} (V : Space D.E D.RowIndex s) := ∀ p x,
  (D.occurringLabels V p x).Subsingleton
```
