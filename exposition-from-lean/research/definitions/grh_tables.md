---
type: definition
title: "The space of tables: Weyl coordinate vectors on the small space indexed by member choices and small classes"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_lift_index, grh_member_index, grh_small_classes, grh_aux_pair, grh_weyl_index, grh_weyl_gram, grh_weyl_norm_sq, grh_data_e, grh_data_phi]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.Tables"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "32-32"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), $`D`$ an [admissible datum](grh_data_2.md) over $`P`$ with [CM field](grh_data_e.md) $`E`$ and set of [infinite places](grh_data_phi.md) $`\Phi=V_E^\infty`$, and $`j`$ in the [lift index set](grh_lift_index.md). Let $`S`$ be the small index set and $`\mathcal C`$ the set of [small classes](grh_small_classes.md) of $`D`$, and $`\mathcal M_j`$ the set of [member choices](grh_member_index.md) of $`D`$ at $`j`$. Let $`O_{1,j}`$ be the [auxiliary pair](grh_aux_pair.md) of $`D`$ at the trivial tame character and $`j`$ (the untwisted auxiliary pair), and $`\kappa^-=k^-_{O_{1,j}}`$ its minus column counts, viewed as a map $`\Phi\to(\mathbb N\to\mathbb N)`$.

*Small form values.* Since $`E`$ is a number field ($`[E:\mathbb Q]<\infty`$), the place set $`\Phi`$ is finite, and the small index set $`S`$ is finite (defined in [small classes](grh_small_classes.md) as a disjoint union of the finite row index set of $`D`$ and a finite index block). Let $`I_{S,\kappa^-}`$ be the [Weyl index set](grh_weyl_index.md) of shape $`\kappa^-`$ on $`S`$ (for the constant row family $`n_\tau=S`$, $`\tau\in\Phi`$), which is finite, and let $`X_j=\mathbb C^{I_{S,\kappa^-}}`$ be the space of all complex functions on it. Let $`G=G_{S,\kappa^-}`$ be the integer [Weyl Gram matrix](grh_weyl_gram.md) for $`\Phi`$, the constant row family $`n_\tau=S`$, and $`\kappa^-`$, viewed entrywise in $`\mathbb C`$. By [positive definiteness of the complex Weyl Gram matrix](../assets/grh_weyl_gram_pos_def.md) applied to the finite set $`\Phi`$, the constant family of finite row sets $`n_\tau=S`$ ($`\tau\in\Phi`$), and $`\kappa=\kappa^-`$, the matrix $`G`$ is Hermitian and for every nonzero $`\xi\in X_j`$ the scalar $`\sum_{u\in I_{S,\kappa^-}}\overline{\xi_u}\,(G\xi)_u=\bar\xi^{\mathsf T}G\,\xi`$ is real and strictly positive. Hence the sesquilinear pairing
```math
\langle\xi,\eta\rangle=\bar\xi^{\mathsf T}G\,\eta=\sum_{u\in I_{S,\kappa^-}}\overline{\xi_u}\,(G\eta)_u
```
(conjugate-linear in the first variable and complex-linear in the second) defines a Hermitian inner product on $`X_j`$. Moreover, for every $`\xi\in X_j`$, the diagonal value $`\langle\xi,\xi\rangle=\bar\xi^{\mathsf T}G\,\xi`$ is real and nonnegative (being $`0`$ for $`\xi=0`$ and strictly positive for $`\xi\ne 0`$), so it coincides with its real part $`\mathrm{Re}(\bar\xi^{\mathsf T}G\,\xi)`$, which is the [Weyl squared norm](grh_weyl_norm_sq.md) of $`\xi`$; thus the induced squared norm is $`\|\xi\|^2=\langle\xi,\xi\rangle=\mathrm{Re}(\bar\xi^{\mathsf T}G\,\xi)`$.

*Tables.* The space of tables is the finite orthogonal ($`\ell^2`$) direct sum
```math
T_j=\bigoplus_{a\in\mathcal M_j\times\mathcal C}X_j ,
```
that is, the complex vector space of all families $`\zeta=(\zeta_a)_{a\in\mathcal M_j\times\mathcal C}`$ with $`\zeta_a\in X_j`$, with inner product $`\langle\zeta,\zeta'\rangle=\sum_a\langle\zeta_a,\zeta'_a\rangle`$. For $`i\in\mathcal M_j`$ we write $`\zeta_{i,\bullet}`$ for the function $`c\mapsto\zeta_{(i,c)}`$ on $`\mathcal C`$.

## Formalization

```lean
@[implicit_reducible] def SmallFormValues :=
  WeylIndex D.SmallIndex (untwistedAuxPair j).colsMinus → ℂ

instance : NormedAddCommGroup (SmallFormValues j) := Matrix.toNormedAddCommGroup _ weylGram_posDef

abbrev Data.Tables := PiLp 2 fun _ : MemberIndex j × D.SmallClasses ↦ SmallFormValues j
```
