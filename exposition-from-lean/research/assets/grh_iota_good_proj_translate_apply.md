---
type: lemma
title: "Evaluation of the theta lift of a translated good projection"
status: draft
source:
  kind: note
depends_on: [grh_iota_principal_rep, grh_as_algebra_hom_eq_sum, grh_card_res_field, grh_prod_places_le_iff]
uses_definitions: [grh_data_2, grh_good_proj_translate, grh_data_g, grh_data_e0, grh_group_lift, grh_parameters_2, grh_row_index, grh_chosen_place, grh_principal_forms, grh_space_y, grh_type_kernel, grh_param_w, grh_signs_y, grh_data_tame_char, grh_data_iota, grh_columns_y, grh_last_entry, grh_weyl_index, grh_principal_rep, grh_alg_form, grh_alg_form_rep, grh_data_level_places, grh_data_u1d52a, grh_data_y, grh_level_modulus, grh_modulus_places, grh_fin_place_q]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.iota_goodProjTranslate_apply"
  module: "New.Rows.MonomialCoefficientVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MonomialCoefficientVector.lean"
  lines: "38-41"
  statement_hash: "bc75cdefc75a"
  proof_hash: "371dc600f884"
---

## Statement

Let $`P`$ be a parameter record and $`D\in\mathrm{Data}(P)`$ admissible data. Write $`E=E_D`$, $`m=m_D`$, and $`I=I_{Y,D}(m)`$. Let $`G=\mathsf G`$ be the finite product of the groups $`\mathrm{GL}_{I_{Y_0}}(k_w)`$ indexed by pairs $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w\in \mathcal P^{D}(i)`$, where $`I_{Y_0}`$ indexes the basis of the initial row space of $`D`$ and $`k_w`$ is the residue field at $`w`$. Let $`V=\mathcal F_D(Y^{(D)}(0))`$ be the complex space of forms of type $`e^{\mathrm{type}}(l_W,\epsilon_{Y_{\bullet}}(0))`$ fixed by the principal level at the chosen places. Write $`e_0={e^{\mathrm{good}}}_0\in\mathbb C[G]`$ and let $`e_0[t]`$ denote its coefficient at $`t\in G`$.

For every $`\vartheta\in \mathrm{Tame}(D)`$, every $`s\in G`$, every $`z\in V`$, and every $`g\in G_f(E,I)`$, one has

```math
\bigl(\iota_\vartheta(p_s(z))\bigr)(g)
 =\sum_{t\in G}\bigl(|G|e_0[t]\bigr)\,\bigl(\iota_\vartheta(z)\bigr)\bigl(gL_\vartheta(ts)\bigr).
```

Here $`G_f(E,I)`$ is the finite adelic unitary group for the identity Hermitian matrix on $`I`$. The vector $`p_s(z)\in V`$ is the underlying vector of the image of $`z`$ under the translated good-component map at $`s`$, and $`L_\vartheta(u)`$ is the chosen adelic lift of $`u`$ for $`\vartheta`$ viewed in $`G_f(E,I)`$. This chosen integral lift reduces to $`\mathrm{diag}(u_w,1)`$ at the chosen places and to the identity at the places of the modulus of $`\vartheta`$. The map $`\iota_\vartheta`$ is the chain of theta lifts followed by conversion to algebraic forms of weight $`(\kappa_Y,e^{\mathrm{det}}_D(m))`$. The equality is in the complex coordinate space $`\mathbb C^{I^{\mathrm{Weyl}}(I,\kappa_Y)}`$, and $`|G|`$ is viewed as a complex scalar.

## Proof

Fix $`\vartheta`$, $`s`$, $`z`$, and $`g`$ as in the statement. Let $`Q`$ be the finite set of twist places of $`\vartheta`$, which indexes the twist part of the level-place datum attached to $`D`$ and $`\vartheta`$ ([Level places attached to admissible data and a tame character](../definitions/grh_data_level_places.md)). The modulus of $`\vartheta`$ is the tame-only modulus $`\mathfrak m_{D,\vartheta}(0,\mathrm{true})`$. By [Definitions A.425](../definitions/grh_data_u1d52a.md) and [A.229](../definitions/grh_level_modulus.md), the chosen-place factor is the zeroth power and hence the unit ideal. The underlying ideal of the modulus is therefore

```math
J_\vartheta=\prod_{v\in Q}\mathfrak p_v,
```

where $`\mathfrak p_v`$ is the nonzero prime ideal corresponding to $`v`$.

By [Definition A.264](../definitions/grh_modulus_places.md), a finite place $`w`$ belongs to $`\mathrm{places}(\mathfrak m_{D,\vartheta}(0,\mathrm{true}))`$ exactly when $`J_\vartheta\subseteq\mathfrak p_w`$. If $`Q`$ is nonempty, apply [Containment of a product of finite-place ideals in a finite-place ideal](grh_prod_places_le_iff.md) to the family indexed by $`Q`$ to obtain

```math
J_\vartheta\subseteq\mathfrak p_w
\quad\Longleftrightarrow\quad
\exists v\in Q,\ v=w
\quad\Longleftrightarrow\quad
w\in Q.
```

If $`Q=\varnothing`$, the product is the unit ideal, which is contained in no proper prime ideal. Thus the set of modulus places is $`Q`$ in all cases.

For each $`u\in G`$, the chosen lift $`L_\vartheta(u)`$ is integral and unitary on the stage-$`m`$ index set $`I`$ ([Definitions A.313](../definitions/grh_data_y.md) and [A.325](../definitions/grh_group_lift.md)). Its reduction at a chosen index $`(i,w)`$ is $`\mathrm{diag}(u_{(i,w)},1)`$, and its reduction at each twist place is the identity. Hence it reduces to the identity at every place of the modulus.

The chosen index set is finite ([Level places attached to admissible data and a tame character](../definitions/grh_data_level_places.md)). At each chosen index $`(i,w)`$, [Cardinality of the residue field at a finite place](grh_card_res_field.md) gives $`|k_w|=q_w`$, where $`q_w`$ is a finite integer ([Definition A.106](../definitions/grh_fin_place_q.md)). The row index set $`I_{Y_0}`$ is finite by [Definition A.311](../definitions/grh_row_index.md). Thus the set of all matrices $`k_w^{I_{Y_0}\times I_{Y_0}}`$ is finite, and its subset $`\mathrm{GL}_{I_{Y_0}}(k_w)`$ of invertible matrices is finite. Therefore $`G`$ is finite. If the chosen index set is empty, its product has one element, the empty family. Choose a finite enumeration of $`G`$.

Write $`\sigma=\rho_D^{\mathrm{pr}}(Y^{(D)}(0))`$ for the representation of $`G`$ on $`V`$ and $`A=\sigma^{\mathrm{alg}}(e_0)`$ for the endomorphism obtained from its group-algebra extension. Taking the underlying vector in the translated good-component map ([Definition A.339](../definitions/grh_good_proj_translate.md)) gives $`p_s(z)=|G|\,A(\sigma(s)z)`$. With the chosen enumeration, [Lemma A.15](grh_as_algebra_hom_eq_sum.md) gives $`A=\sum_{t\in G}e_0[t]\,\sigma(t)`$. By the representation law ([Definition A.434](../definitions/grh_principal_rep.md)), $`\sigma(t)(\sigma(s)z)=\sigma(ts)z`$. Hence

```math
p_s(z)=\sum_{t\in G}\bigl(|G|e_0[t]\bigr)\,\sigma(ts)z.
```

Apply the complex-linear map $`\iota_\vartheta`$ ([Definition A.337](../definitions/grh_data_iota.md)) and evaluate at $`g`$. Evaluation is linear because the algebraic forms are a complex linear subspace of a function space with pointwise operations (Algebraic forms of weight $`(\kappa,e)`$ on the standard definite unitary space [↗](../definitions/grh_alg_form.md)). For each $`t\in G`$, equivariance at $`ts`$ ([equivariance under the chosen adelic lifts](grh_iota_principal_rep.md)) identifies $`\iota_\vartheta(\sigma(ts)z)`$ with the right translation of $`\iota_\vartheta(z)`$ by the same chosen lift $`L_\vartheta(ts)`$. Its value at $`g`$ is $`\bigl(\iota_\vartheta(z)\bigr)(gL_\vartheta(ts))`$ by the right-translation formula (Right translation on algebraic forms of weight $`(\kappa,e)`$ [↗](../definitions/grh_alg_form_rep.md)). Substituting in the finite sum gives

```math
\bigl(\iota_\vartheta(p_s(z))\bigr)(g)
=\sum_{t\in G}\bigl(|G|e_0[t]\bigr)\,
 \bigl(\iota_\vartheta(z)\bigr)\bigl(gL_\vartheta(ts)\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MonomialCoefficientVector.lean#L38-L41)

```lean
lemma Data.iota_goodProjTranslate_apply {P} {D : Data P} ϑ s z g : (ι ϑ (D.goodProjTranslate s
  z).1).1 g = ∑ t, (Nat.card D.G * D.e₀.coeff t) • (ι ϑ z).1 (g * groupLift ϑ (t * s)) := by
  simp [asAlgebraHom_eq_sum, ← Module.End.mul_apply, ← map_mul, iota_principalRep, Finset.smul_sum,
    mul_smul]
```
