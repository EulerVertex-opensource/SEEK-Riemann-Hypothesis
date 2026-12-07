---
type: lemma
title: "Injectivity of the theta-lift chain at principal level"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_triangle, grh_inner_iota_at_level, grh_weyl_norm_sq_weyl_eval_perm_array, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_iota_at_level, grh_parameters_2, grh_data_2, grh_data_twist, grh_param_w, grh_columns_y, grh_last_entry, grh_last_level_char, grh_last_res_level, grh_tri_form, grh_tri_base, grh_chosen_level, grh_tri_neg_equiv, grh_weighted_chain, grh_tri_lift, grh_triangle_order, grh_weyl_index, grh_is_triangle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.iotaAtLevel_injective"
  module: "New.Exchange.ChainNorms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/ChainNorms.lean"
  lines: "53-55"
  statement_hash: "39b380e8e470"
  proof_hash: "96553a327041"
---

## Statement

Let $`P`$ be any [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be any [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`m`$ be the number of theta lifts of $`D`$. For every $`m`$-fold twist $`\vartheta`$ of $`D`$, the [lift chain with target restricted to the prescribed level and character](../definitions/grh_iota_at_level.md) $`\iota^{\mathrm{lev}}_\vartheta`$, taken at the underlying tame character of $`\vartheta`$, is injective. Here an $`m`$-fold twist is a [twist](../definitions/grh_data_twist.md) whose tame characters $`\psi_w`$ satisfy $`\psi_w^j\ne 1`$ for every integer $`j\in\{1,\ldots,m\}`$ and every $`w`$ in its finite set $`Q`$. This condition is vacuous when $`Q`$ is empty.

The domain is the complex vector space of forms on $`U(Y_0)`$ of archimedean parameter $`\varsigma`$ (the [doubled row parameter](../definitions/grh_param_w.md) $`l_W`$ in the doubled convention) fixed by the principal congruence subgroup at the chosen places above $`g_0`$ and $`g_1`$. That subgroup consists of elements of the standard integral level whose reductions are the identity at those places. The map applies the prescribed chain of $`m`$ theta lifts and passes to algebraic forms on the definite group $`U(Y_m)`$. Its codomain is the space of algebraic forms of weight $`(c_Y,e_m)`$, with $`c_Y`$ the [column multiplicities](../definitions/grh_columns_y.md) and $`e_m`$ the [determinant exponent](../definitions/grh_last_entry.md) at stage $`m`$, on which right translation by the level subgroup $`K_\vartheta`$ acts through the pullback of the [last-level character](../definitions/grh_last_level_char.md) $`\chi_\vartheta`$ along reduction. Here $`K_\vartheta`$ consists of elements of the standard integral level whose reductions lie in the [final residue-level subgroup](../definitions/grh_last_res_level.md) $`L_\vartheta`$, meaning that they are the identity at the chosen places and block upper triangular at the places in $`Q`$ for the block decomposition of $`Y_m`$.

## Proof

Write $`V`$ for the domain and $`T`$ for the linear map $`\iota^{\mathrm{lev}}_\vartheta`$. Suppose $`y\in V`$ and $`Ty=0`$. In the triangle indexed by $`z=\mathrm{false}`$, the form space at row $`0`$, stage $`n`$ is the [space of forms at the triangle node](../definitions/grh_tri_form.md) $`\mathcal F^{\triangle}_{\mathrm{false},0,n}`$ on $`Y_n`$ with the prescribed archimedean type. Its [base subspace](../definitions/grh_tri_base.md) $`\mathcal B_{\mathrm{false}}`$ is $`V`$. Indeed, at stage $`0`$ the doubled parameter is $`l_W`$, and $`\mathcal B_{\mathrm{false}}`$ uses the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md) $`K_{\mathrm{chosen}}`$, the same congruence subgroup that defines the principal forms. The row-$`0`$ base embedding is the inclusion into the ambient form space, since the [identification](../definitions/grh_tri_neg_equiv.md) $`y\mapsto y^{(0)}`$ for $`z=\mathrm{false}`$ is the identity.

Let $`C_\vartheta`$ be the [weighted chain](../definitions/grh_weighted_chain.md) in row $`0`$ from stage $`0`$ to stage $`m`$, and write $`\widetilde y`$ for the image of $`y`$ under that inclusion. By the definition of the weighted chain, the arrow from stage $`n`$ to stage $`n+1`$ is the [triangle theta lift](../definitions/grh_tri_lift.md) $`\theta^{\triangle}_{\mathrm{false},0,n}`$ multiplied by the [triangle order](../definitions/grh_triangle_order.md) $`\lvert\mathrm{GL}_{I_{\mathrm{false}}(0,n)}(R_{\mathrm{false}})\rvert`$. These weights are nonzero for every twist and every stage. Each is the cardinality of a general linear group over the finite residue ring of the triangle modulus, and the group contains the identity.

Let $`K_0`$ be the standard integral subgroup at the target rank, and let $`W=I_{I_m,c_Y}`$ be the finite [Weyl index set](../definitions/grh_weyl_index.md), where $`I_m`$ is the basis index set of $`Y_m`$. At each infinite place $`\tau`$, choose a bijection from the finite row set $`I_m`$ to $`\{0,\ldots,|I_m|-1\}`$. For this finite family of row numberings and the column multiplicities $`c_Y`$, the [Weyl evaluation at the resulting permutation array has squared Gram norm one](grh_weyl_norm_sq_weyl_eval_perm_array.md). If $`W`$ were empty, the Gram pairing of the evaluation vector with itself would be an empty sum and hence zero. Thus $`|W|>0`$. The family of chosen places and twist places is finite, and $`K_\vartheta`$ consists of the elements of $`K_0`$ reducing into $`L_\vartheta`$ at that family. By [part 7 of the adelic level subgroup result](grh_adelic_cutoff_finite_volume_level.md), $`K_\vartheta`$ is an open subgroup contained in $`K_0`$. Its cosets form an open cover of the compact group $`K_0`$, so there are finitely many of them. The identity coset gives $`[K_0:K_\vartheta]>0`$.

Apply the [inner product formula for the algebraic images of the weighted chain](grh_inner_iota_at_level.md) with both arguments equal to $`y`$. Using $`Ty=0`$ gives

```math
0=[K_0:K_\vartheta]\,|W|\,\langle C_\vartheta\widetilde y,C_\vartheta\widetilde y\rangle.
```

Both integer factors remain nonzero in $`\mathbb C`$. Cancelling them and using positive definiteness of the Petersson inner product gives $`C_\vartheta\widetilde y=0`$. The triangle supplied by the [existence of a triangle of theta lifts and descents](grh_exists_is_triangle.md) for $`z=\mathrm{false}`$ is a [weighted triangle](../definitions/grh_is_triangle.md). Fix $`\vartheta`$ and write $`w(k)`$ for the stage-$`k`$ weight, $`a_{i,k}`$ for the lift, $`d_{i,k}`$ for the descent, and $`j_i`$ for the base isometry into row $`i`$.

We prove by induction on $`L`$ that for every $`i`$ with $`i+L\le m`$ and every $`x\in V`$, vanishing of the length-$`L`$ weighted chain on $`j_i x`$ implies $`x=0`$. At $`L=0`$ the chain is the identity, and $`j_i`$ is an isometry. For $`L=n+1`$, put $`u_0=j_i x`$ and $`u_{k+1}=a_{i,k}u_k`$ for $`0\le k\le n`$. The weighted chain has value $`\bigl(\prod_{k=0}^n w(k)\bigr)u_{n+1}`$, so its vanishing gives $`u_{n+1}=0`$. Since $`i< m`$, the length-one condition supplies $`v\in V`$ with $`j_{i+1}v=d_{i,0}u_1`$ and $`v=0\Rightarrow x=0`$.

For $`0\le k\le n`$, the unweighted prefix of length $`k`$ on $`j_{i+1}v`$ is a scalar multiple of $`d_{i,k}u_{k+1}`$. At $`k=0`$ this is the defining equality for $`v`$. For $`k< n`$, we have $`i+k+1< i+n+1\le m`$. Apply the square law at $`(i,k)`$ to $`u_{k+1}`$ and pair against every vector in the target space. Since $`w(k)\ne0`$, nondegeneracy of the inner product makes $`a_{i+1,k}d_{i,k}u_{k+1}`$ a scalar multiple of $`d_{i,k+1}a_{i,k+1}u_{k+1}=d_{i,k+1}u_{k+2}`$. Linearity gives the prefix claim at $`k+1`$. At $`k=n`$ the prefix vanishes because $`u_{n+1}=0`$, so its weighted version also vanishes. As $`(i+1)+n\le m`$, the induction hypothesis gives $`v=0`$, hence $`x=0`$. Taking $`i=0`$, $`L=m`$ and $`x=y`$ now gives $`y=0`$.

If $`Tx=Ty`$, linearity gives $`T(x-y)=0`$. The kernel calculation yields $`x-y=0`$, so $`x=y`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/ChainNorms.lean#L53-L55)

```lean
/-- For every twist ϑ whose first m powers are twists, the composite ι_ϑ of the m theta lifts from
U(Y₀) to the definite U(Y_m) is injective on forms of principal level g on U(Y₀).

Proved from the norm formula `inner_iotaAtLevel`. -/
@[simp] lemma iotaAtLevel_injective : Function.Injective (D.iotaAtLevel ϑ) := .of_ker _ fun y e ↦
  (D.exists_isTriangle _).choose_spec.eq_zero_of_weightedChain D.m 0 (by simp) _
  (by simpa [e, -Fintype.card_pi] using! D.inner_iotaAtLevel ϑ y y)
```
