---
type: lemma
title: "The scaled good projection of a translate preserves integrality after lifting"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gauge_smul, grh_iota_good_proj_translate_apply, grh_weyl_gauge_sum_le, grh_weyl_gauge_mul, grh_kf_le_local_level, grh_is_central_proj_e0, grh_norm_le_one_of_is_integral]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_data_2, grh_iota_at_level, grh_integral_forms, grh_good_proj_translate, grh_group_lift, grh_data_tame_char, grh_principal_forms, grh_space_y, grh_columns_y, grh_last_entry, grh_last_res_level, grh_last_level_char, grh_data_level_places, grh_data_g, grh_principal_rep, grh_data_e0, grh_weyl_gauge]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.goodProjTranslate_mem_integralForms"
  module: "New.Rows.MonomialCoefficientVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MonomialCoefficientVector.lean"
  lines: "47-54"
  statement_hash: "7dca0715340a"
  proof_hash: "7591b56d843d"
---

## Statement

Let $`P`$ be a set of parameters and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`\ell`$ be a prime natural number, and fix an $`\ell`$-adic place $`j\colon\mathbb C\to\mathbb C_\ell`$, given by a ring homomorphism. Let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$, let $`a\in\mathbb C`$, and let $`z\in\mathcal F_D(Y_0)`$ be a form of [principal level](../definitions/grh_principal_forms.md) on the [chosen space](../definitions/grh_space_y.md) $`Y_0`$.

Let $`\iota^{\mathrm{lev}}_\vartheta`$ be the [theta-lift chain with its target restricted to the prescribed level](../definitions/grh_iota_at_level.md). Its target is the space $`\mathcal A_{\kappa,e}`$ of algebraic forms on $`Y_m`$ of weight $`(\kappa,e)=(c_Y,e_m)`$, given by the [column multiplicities](../definitions/grh_columns_y.md) $`c_Y`$ and the [determinant exponent](../definitions/grh_last_entry.md) $`e_m`$, with level the [final residue-level subgroup](../definitions/grh_last_res_level.md) $`L_\vartheta`$ and character the [last-level character](../definitions/grh_last_level_char.md) $`\chi_\vartheta`$ at the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$. Let $`\mathcal A^{\mathrm{int}}_{\kappa,e}(j)`$ be the [integral forms](../definitions/grh_integral_forms.md) at $`j`$ in this target. Suppose $`a\,\iota^{\mathrm{lev}}_\vartheta(z)\in\mathcal A^{\mathrm{int}}_{\kappa,e}(j)`$. Then for every $`s`$ in the [product](../definitions/grh_data_g.md) $`\mathsf G`$ of general linear groups at the chosen places,

```math
a\,\iota^{\mathrm{lev}}_\vartheta\bigl(|\mathsf G|\,\rho(e_0)\rho(s)z\bigr)\in\mathcal A^{\mathrm{int}}_{\kappa,e}(j),
```

where $`\rho=\rho_{D,Y_0}`$ is the [principal-level representation](../definitions/grh_principal_rep.md) of $`\mathsf G`$ on the forms on $`Y_0`$, extended linearly to $`\mathbb C[\mathsf G]`$, and $`e_0`$ is the [good central idempotent](../definitions/grh_data_e0.md). The argument of $`\iota^{\mathrm{lev}}_\vartheta`$ is the underlying principal-level form of $`T_s(z)`$, the image of $`z`$ under the [translated good-component map](../definitions/grh_good_proj_translate.md).

## Proof

Let $`\Gamma=G_f(E,I_{Y_m})`$ be the finite adelic unitary group on which the lifted forms are evaluated. Write $`\lVert\xi\rVert_{j,g}`$ for the [Weyl gauge](../definitions/grh_weyl_gauge.md) at $`g\in\Gamma`$ of a coefficient vector $`\xi`$, at the place $`j`$ and the weight of the target. By the definition of integral forms, a form $`F`$ in the target lies in $`\mathcal A^{\mathrm{int}}_{\kappa,e}(j)`$ exactly when $`\lVert F(g)\rVert_{j,g}\le 1`$ for every $`g\in\Gamma`$.

Fix $`s\in\mathsf G`$ and put $`F=a\,\iota^{\mathrm{lev}}_\vartheta(z)`$ and $`F_s=a\,\iota^{\mathrm{lev}}_\vartheta(|\mathsf G|\,\rho(e_0)\rho(s)z)`$. For each $`t\in\mathsf G`$, let $`c_t=|\mathsf G|\,e_0(t)`$, where $`e_0(t)`$ is the coefficient of $`t`$ in $`e_0`$, and let $`k_t\in\Gamma`$ be the underlying element of the [chosen adelic lift](../definitions/grh_group_lift.md) $`\widetilde{(ts)}_\vartheta`$. [The evaluation of the theta lift of a translated good projection](grh_iota_good_proj_translate_apply.md) gives, after distributing the scalar $`a`$ over the finite sum and commuting the two complex scalars in each term,

```math
F_s(g)=\sum_{t\in\mathsf G}c_t\,F(gk_t)\qquad(g\in\Gamma).
```

By [the conjugation invariance of the coefficients](grh_is_central_proj_e0.md) of $`e_0`$ and the character determined by a central idempotent, the function $`t\mapsto c_t`$ is a character of the finite group $`\mathsf G`$. Its values are integral over $`\mathbb Z`$, as values of a character of a finite group. Thus the bound for images of $`\mathbb Z`$-integral elements gives $`|j(c_t)|_\ell\le 1`$ for every $`t\in\mathsf G`$.

Each $`k_t`$ belongs to the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0`$ by construction of the lift. Applying [the inclusion of the integral subgroup in every local-level subgroup](grh_kf_le_local_level.md) to the set of places above $`\ell`$ shows that $`k_t`$ lies in the subgroup $`K_\ell`$ integral above $`\ell`$. Hence [the right invariance of the Weyl gauge](grh_weyl_gauge_mul.md) gives $`\lVert\xi\rVert_{j,g}=\lVert\xi\rVert_{j,gk_t}`$ for every coefficient vector $`\xi`$. Using [the homogeneity of the Weyl gauge](grh_weyl_gauge_smul.md) and the hypothesis on $`F`$, we obtain

```math
\bigl\lVert c_tF(gk_t)\bigr\rVert_{j,g}
=|j(c_t)|_\ell\,\bigl\lVert F(gk_t)\bigr\rVert_{j,gk_t}
\le 1.
```

Both factors are nonnegative and bounded by $`1`$. Since $`1`$ is nonnegative, [the ultrametric bound for the Weyl gauge of a finite sum](grh_weyl_gauge_sum_le.md) applied to the evaluation formula gives $`\lVert F_s(g)\rVert_{j,g}\le 1`$. This holds for every $`g\in\Gamma`$, so $`F_s\in\mathcal A^{\mathrm{int}}_{\kappa,e}(j)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MonomialCoefficientVector.lean#L47-L54)

```lean
/-- Passage to the good part keeps integrality: for j : ℂ → ℂ_l, a twist ϑ, a in ℂ, s in 𝖦 =
`Data.G` and z in `Data.principalForms` on Y₀, if a·ι(z) is integral at j (ι = `iotaAtLevel` ϑ),
so is a·ι(|𝖦|e₀sz), with e₀ =
`Data.e₀`. -/
lemma Data.goodProjTranslate_mem_integralForms {P} {D : Data P} {l} [Fact l.Prime] (j :
  PadicPlace l) {ϑ} {a : ℂ} {z} (h : a • iotaAtLevel ϑ z ∈ LevelForm.integralForms j) s :
  a • iotaAtLevel ϑ (D.goodProjTranslate s z).1 ∈ LevelForm.integralForms j := fun _ ↦ by
  erw [weylGauge_smul, iota_goodProjTranslate_apply, ← weylGauge_smul,
    Finset.smul_sum]; apply weylGauge_sum_le <;> intros; simp
  grw [smul_comm, weylGauge_smul, norm_le_one_of_isIntegral, one_mul, ← weylGauge_mul]
  exacts [h _, Kf_le_localLevel (groupLift ..).2, norm_nonneg _,
    D.isCentralProj_e₀.isChar.isIntegral _]
```
