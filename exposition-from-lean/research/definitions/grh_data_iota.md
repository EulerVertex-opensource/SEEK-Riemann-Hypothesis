---
type: definition
title: "The chain of theta lifts into algebraic forms"
status: draft
depends_on: [grh_lift_chain_y, grh_to_alg_form, grh_data_tame_char, grh_principal_forms, grh_space_y, grh_alg_form, grh_columns_y, grh_last_entry, grh_form_y, grh_type_kernel, grh_param_y, grh_data_lift_y, grh_form_lift, grh_theta_kernel_y, grh_datum_y, grh_std_level_index, grh_level_y, grh_of_alg_form, grh_space_is_std, grh_is_hc_param_2, grh_data_y]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.ι"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "107-107"
  statement_hash: "7274cb829568"
  proof_hash: "1b6f4dc546dd"
uses_definitions: []
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$, and a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$, we write $`\iota_\vartheta`$ for the map that sends a principal-level form on $`Y_0`$ through the first $`m`$ normalized theta lifts, where $`m`$ is the number of theta lifts, and then applies the algebraic-form identification.

Precisely, it is the complex-linear map
```math
\iota_\vartheta:\mathcal F_D
\longrightarrow
\mathcal A^{\mathrm{sm}}_{c_Y,e_m}(I_m)
```
from the [principal-level forms](grh_principal_forms.md) $`\mathcal F_D`$ on the [chosen space](grh_space_y.md) $`Y_0`$ to the [smooth algebraic forms](grh_alg_form.md) on the basis index set $`I_m`$ of $`Y_m`$, of weight given by the [column multiplicities](grh_columns_y.md) $`c_Y`$ and the [determinant exponent](grh_last_entry.md) $`e_m`$. It is defined by
```math
\iota_\vartheta(f)=\phi_{C_m(f)},
\qquad C_0=\mathrm{id},\qquad
C_{j+1}=\theta^Y_{\vartheta,j}\circ C_j\quad(j\in\mathbb N),
```
so that $`C_m`$ restricted to $`\mathcal F_D`$ is the [composite of the first](grh_lift_chain_y.md) $`m`$ lifts $`\Theta^Y_{\vartheta,m}`$. Here $`\mathcal F_D`$ is included as a subspace of $`\mathcal F(Y_0)`$, and
```math
\mathcal F(Y_j)
=\text{the forms on }Y_j\text{ of type }e_{l_{Y_j},s_j},
```
the [space of forms](grh_form_y.md) whose type is the [product kernel](grh_type_kernel.md) for the [doubled parameter](grh_param_y.md) $`l_{Y_j}`$, where $`s_j`$ is the sign family of $`Y_j`$. Each step is exactly the normalized linear map
```math
\theta^Y_{\vartheta,j}
=[K_0:K^Y_{\vartheta,j}\cap K_0]
\,\Theta^{\mathrm{form}}_{\mathcal K^Y_{\vartheta,j}}\bigl(\varphi^Y_{\vartheta,j},\cdot\bigr),
\qquad\text{from type }e_{l_{Y_j},s_j}\text{ to type }e_{l_{Y_{j+1}},s_{j+1}},
```
the $`j`$th [lift](grh_data_lift_y.md) of the $`Y`$-chain: the [form lift](grh_form_lift.md) for the [theta kernel](grh_theta_kernel_y.md) $`\mathcal K^Y_{\vartheta,j}`$ and the [adelic datum](grh_datum_y.md) $`\varphi^Y_{\vartheta,j}`$, multiplied by the [standard level index](grh_std_level_index.md) of the [congruence level](grh_level_y.md) $`K^Y_{\vartheta,j}`$, viewed in $`\mathbb C`$. The map $`F\mapsto\phi_F`$ is the underlying complex-linear map of the [identification of forms of Harish–Chandra type](grh_to_alg_form.md) on $`Y_m`$ with smooth algebraic forms for the space $`Y_m`$ and parameters $`\kappa=c_Y`$, $`e=e_m`$, and $`l=l_{Y_m}`$. Both hypotheses of that identification hold at the terminal index $`m`$: first, the chosen space $`Y_m`$ is [standard](grh_space_is_std.md), since the defining $`m\le j`$ property of $`Y_j`$ at $`j=m`$ gives constant sign $`s_m=1`$ and identity adelic point; second, by [the doubled Harish–Chandra parameter](../assets/grh_is_hc_param_y.md) on $`Y_m`$, the parameter $`l_{Y_m}`$ is [twice the Harish–Chandra parameter](grh_is_hc_param_2.md) of the weight $`(c_Y,e_m)`$. Explicitly, writing $`N=|I_m|`$ for the cardinality of the [basis index set](grh_data_y.md) $`I_m`$ of $`Y_m`$, for every infinite place $`\tau`$ of the CM field $`E`$ of $`D`$ the map $`l_{Y_m}(\tau)\colon I_m\to\mathbb Z`$ is injective and, for every $`x\in I_m`$, there exists $`p\in\mathbb N`$ with $`p< N`$ such that

```math
l_{Y_m}(\tau)(x)=2\left(e_m(\tau)+\sum_{p< u< N}c_Y(\tau,u)\right)+N-1-2p,
```

where the sum is over natural numbers $`u`$ and the right-hand side is evaluated in $`\mathbb Z`$. This equivalence is the inverse of the [highest-vector coefficient map](grh_of_alg_form.md) $`\phi\mapsto F_\phi`$, restricted to the indicated form space. Thus the chain is taken at the fixed terminal index $`m`$, with no additional free index or hypothesis.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L107-L107)

```lean
def Data.ι := (Space.toAlgForm _ D.isHCParam_Y).1 ∘ₗ liftChainY ϑ _
```
