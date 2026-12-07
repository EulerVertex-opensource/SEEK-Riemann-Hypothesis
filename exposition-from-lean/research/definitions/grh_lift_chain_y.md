---
type: definition
title: "Composite of the first j lifts along the Y-chain"
status: draft
depends_on: [grh_principal_forms, grh_space_y, grh_form_y, grh_data_lift_y, grh_data_tame_char, grh_type_kernel, grh_param_y, grh_signs_y, grh_level_of_2, grh_data_chosen, grh_form_lift, grh_theta_kernel_y, grh_datum_y, grh_std_level_index, grh_level_y]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.liftChainY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "103-104"
  statement_hash: "a216c8ed5e9d"
  proof_hash: "b103c08ab95f"
uses_definitions: []
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$, a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$, and any $`j\in\mathbb N`$, we write $`\Theta^Y_{\vartheta,j}`$ for the complex-linear chain lift obtained by including the principal-level forms on $`Y_0`$ into the ambient form space and then applying the first $`j`$ prescribed linear lifts in order.

Write
```math
F_r=\mathcal F(Y_r),\ \text{the forms on }Y_r\text{ of type }e_{l_{Y_r},\epsilon_{Y_r}},
\qquad A_0=\mathcal F_D\subseteq F_0,
```
and let $`\iota:A_0\hookrightarrow F_0`$ be the submodule inclusion. Here $`\mathcal F(Y_r)`$ is the [space of forms](grh_form_y.md) on the [chosen space](grh_space_y.md) $`Y_r`$ whose type is the [product kernel](grh_type_kernel.md) $`e_{l_{Y_r},\epsilon_{Y_r}}`$ attached to the [doubled parameter](grh_param_y.md) $`l_{Y_r}`$ and the [signs](grh_signs_y.md) $`\epsilon_{Y_r}`$. The space $`A_0=\mathcal F_D`$ of [principal-level forms](grh_principal_forms.md) is the subspace of $`F_0`$ fixed, under the form representation, by the [congruence level subgroup](grh_level_of_2.md) $`K`$ cut out at the [underlying chosen places](grh_data_chosen.md) by the trivial subgroup; its defining character is trivial. For each $`r\in\mathbb N`$, put
```math
L_r=\theta^Y_{\vartheta,r}
=[K_0:K^Y_{\vartheta,r}\cap K_0]\,
\Theta^{\mathrm{form}}_{\mathcal K^Y_{\vartheta,r}}\bigl(\varphi^Y_{\vartheta,r},\cdot\bigr)
:F_r\longrightarrow F_{r+1},
```
the $`r`$th [lift](grh_data_lift_y.md) of the $`Y`$-chain. It is the [form lift](grh_form_lift.md) for the [theta kernel](grh_theta_kernel_y.md) $`\mathcal K^Y_{\vartheta,r}`$ and the [adelic datum](grh_datum_y.md) $`\varphi^Y_{\vartheta,r}`$, with source and target types those defining $`F_r`$ and $`F_{r+1}`$, multiplied by the [standard level index](grh_std_level_index.md) of the [congruence level](grh_level_y.md) $`K^Y_{\vartheta,r}`$ relative to the standard lattice stabilizer $`K_0`$, viewed in $`\mathbb C`$. The definition is
```math
\Theta^Y_{\vartheta,j}:A_0\longrightarrow_{\mathbb C}F_j,
\qquad
\Theta^Y_{\vartheta,j}=C_j\circ\iota,
\qquad
C_0=\mathrm{id}_{F_0},\quad C_{r+1}=L_r\circ C_r,
```
so that $`C_j=L_{j-1}\circ\cdots\circ L_0`$ is the initial composite of the sequence $`(L_r)`$. Thus the empty composite at $`j=0`$ gives $`\iota`$. The maps are the chosen linear maps $`\Theta^{\mathrm{form}}`$ and $`\theta^Y_{\vartheta,r}`$, defined on all of $`F_r`$; the definition imposes no condition $`j< m`$ or $`j\le m`$, where $`m`$ is the number of theta lifts. Each $`Y_r`$ denotes the fixed chosen space, and the standard level index is the natural-valued relative index $`[K_0:K^Y_{\vartheta,r}\cap K_0]`$, equal to $`0`$ if it is infinite, viewed in $`\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L103-L104)

```lean
def Data.liftChainY : D.principalForms (D.spaceY 0) →ₗ[ℂ] D.FormY j :=
  compUpTo (liftY ϑ) j ∘ₗ (D.principalForms _).subtype
```
