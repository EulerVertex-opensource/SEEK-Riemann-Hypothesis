---
type: lemma
title: "Invariance of the twisted pairing under the chosen residue-group action"
status: draft
source:
  kind: note
depends_on: [grh_is_of_fin_order_prod_psi_det, grh_smooth_pairing_form_translation, grh_gram_form_map_weight_rep]
uses_definitions: [grh_inner_at, grh_form_action, grh_aux_pair_2, grh_form_v, grh_aux_level, grh_aux_level_char, grh_aux_pair_det_exp, grh_to_smooth_form, grh_smooth_pairing, grh_std_level_index, grh_lift_residue, grh_first_block_hom, grh_chosen_gl_rep, grh_level_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.innerAt_formAction"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "66-70"
  statement_hash: "6f5fa7a2d472"
  proof_hash: "fa5e16fd3322"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`I_{\mathrm{ch}}`$ for the index set of its chosen places, $`w^{\mathrm{ch}}_i`$ for the chosen place at $`i\in I_{\mathrm{ch}}`$, and $`k_w=\mathcal O_{E_w}/\mathfrak m_{E_w}`$. Let $`\mathcal F_V`$ be the space of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) on the standard definite unitary space $`I_n`$, with the [auxiliary residue level subgroup](../definitions/grh_aux_level.md) $`\bar K_O`$, the [auxiliary level character](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$, and weight $`(\kappa_O,e_O)`$, where $`e_O`$ is the [determinant exponent](../definitions/grh_aux_pair_det_exp.md). Let $`\rho_O`$ be the [determinant-twisted right translation](../definitions/grh_form_action.md) of $`\prod_{i\in I_{\mathrm{ch}}}\mathrm{GL}_r(k_{w^{\mathrm{ch}}_i})`$ on $`\mathcal F_V`$. For every field automorphism $`\sigma`$ of $`\mathbb C`$, every $`g\in\prod_{i\in I_{\mathrm{ch}}}\mathrm{GL}_r(k_{w^{\mathrm{ch}}_i})`$, and every $`x,y\in \mathcal F_V`$, one has

```math
\big\langle \rho_O(g)x,\,\rho_O(g)y\big\rangle_\sigma
=\langle x,y\rangle_\sigma.
```

Here $`\langle\cdot,\cdot\rangle_\sigma`$ is the [index-normalized twisted Weyl pairing](../definitions/grh_inner_at.md) on level forms at $`\sigma`$. It is semilinear in its first argument for $`z\mapsto\sigma^{-1}(\overline{\sigma(z)})`$ and complex-linear in its second argument.

## Proof

Fix $`\sigma,g,x,y`$. Write $`j`$ for the [inclusion](../definitions/grh_to_smooth_form.md) of $`\mathcal F_V`$ into the ambient space $`\mathcal A_{\kappa_O,e_O}`$ of smooth forms of the same weight. Let $`\langle\cdot,\cdot\rangle_{B_\sigma}`$ be the [normalized sesquilinear pairing on smooth forms](../definitions/grh_smooth_pairing.md) formed from the coefficient form $`B_\sigma`$ given by the integer Weyl Gram matrix with first-variable conjugation $`c_\sigma(z)=\sigma^{-1}(\overline{\sigma(z)})`$. The coefficient form has the rational unitary invariance required by this pairing. Indeed, applying $`\sigma`$ to its value gives the ordinary Gram form on the coordinate vectors with $`\sigma`$ applied entrywise, since $`\sigma`$ fixes the integer matrix entries and $`\sigma(c_\sigma(z))=\overline{\sigma(z)}`$. The required equality then follows from [the Gram form invariance after applying a complex ring endomorphism to weight coordinates](grh_gram_form_map_weight_rep.md) and injectivity of $`\sigma`$. By the definition of $`\langle\cdot,\cdot\rangle_\sigma`$,

```math
\langle u,v\rangle_\sigma=m \langle ju,jv\rangle_{B_\sigma},
```

where $`m=[K_0:K\cap K_0]`$ is the [standard level index](../definitions/grh_std_level_index.md) of the congruence level $`K`$ of $`\mathcal F_V`$, viewed in $`\mathbb C`$.

Set $`\lambda=\prod_{i\in I_{\mathrm{ch}}}\psi_{w^{\mathrm{ch}}_i}(\det g_i)`$, with $`\psi_w`$ the tame characters of $`O`$. Let $`a`$ be the [chosen lift](../definitions/grh_lift_residue.md) of the [first-block embedding](../definitions/grh_first_block_hom.md) $`\mathrm{diag}_{u_O}(g,1)`$, where $`u_O`$ is the injection of $`O`$. Thus $`a`$ lies in the standard integral subgroup of the finite adelic unitary group and reduces to the block extension $`\mathrm{diag}(g_i,1)`$ at the chosen places and to the identity at the twist places. Write $`R_a`$ for right translation by $`a`$ on the ambient smooth forms. Expanding the definitions of $`\rho_O`$, of the [chosen-place representation on level vectors](../definitions/grh_chosen_gl_rep.md) $`\rho_{O,\pi}`$, and of the [representation on a level space](../definitions/grh_level_rep.md) $`\rho^{\mathrm{lev}}_\phi`$ gives $`j(\rho_O(g)u)=\lambda R_a(ju)`$ for every $`u\in \mathcal F_V`$. In this formula $`\rho^{\mathrm{lev}}_\phi`$ restricts the ambient action of the lift, and the right translation on algebraic forms $`R_{\kappa,e}`$ and the right translation on algebraic modular forms $`R_{V,\kappa}`$ both act on the underlying functions by $`f(t)\mapsto f(ta)`$.

Semilinearity in the first argument and linearity in the second give

```math
\begin{aligned}
\big\langle \rho_O(g)x,\rho_O(g)y\big\rangle_\sigma
&=m\,c_\sigma(\lambda)\lambda\,\langle R_a(jx),R_a(jy)\rangle_{B_\sigma}\\
&=c_\sigma(\lambda)\lambda\,\langle x,y\rangle_\sigma.
\end{aligned}
```

The second equality is [the invariance of the smooth pairing under simultaneous right translation](grh_smooth_pairing_form_translation.md) by the same adelic element $`a`$ in both arguments. By [the finite order of the product of tame character values on determinants](grh_is_of_fin_order_prod_psi_det.md) there is an integer $`d>0`$ with $`\lambda^d=1`$. Applying $`\sigma`$ yields $`\sigma(\lambda)^d=1`$, so taking absolute values gives $`|\sigma(\lambda)|=1`$. Consequently,

```math
\sigma\big(c_\sigma(\lambda)\lambda\big)
=\overline{\sigma(\lambda)}\,\sigma(\lambda)
=|\sigma(\lambda)|^2=1.
```

Injectivity of $`\sigma`$ gives $`c_\sigma(\lambda)\lambda=1`$, and substitution gives the asserted equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L66-L70)

```lean
/-- For every automorphism σ of ℂ, the pairing `LevelPlaces.LevelForm.innerAt` at σ on the forms
`AuxPair.FormV` is invariant under the action `AuxPair.formAction` of the finite group ∏_{w ∈ M}
GL_r(k_w), k_w the residue field: ⟨gx, gy⟩_σ = ⟨x, y⟩_σ. -/
lemma AuxPair.innerAt_formAction σ g x y : innerAt σ (O.formAction g x) (O.formAction g y) =
  innerAt σ x y := σ.injective (by
  erw [map_smulₛₗ₂, LinearMap.map_smul, smul_smul, map_mul, map_mul, σ.apply_symm_apply, conj_mul',
    (isOfFinOrder _ (isOfFinOrder_prod_psi_det ..)).norm_eq_one]
  simp; with_unfolding_all exact congr(_ * $(smoothPairing_formTranslation ..)))
```
