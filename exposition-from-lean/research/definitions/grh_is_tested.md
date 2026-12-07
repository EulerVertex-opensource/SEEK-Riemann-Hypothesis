---
type: definition
title: "Tested forms"
status: draft
depends_on: [grh_hecke_poly_on_forms, grh_test_value, grh_cm_type_2, grh_weil_data, grh_aux_pair_2, grh_form_v, grh_level_form, grh_aux_level_char, grh_aux_pair_det_exp, grh_chosen_gl, grh_form_action, grh_frob_value, grh_aux_pair_a, grh_level_places_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AuxPair.IsTested"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "39-40"
  statement_hash: "587a88f8e906"
  proof_hash: "891e90f5f40f"
uses_definitions: [grh_group_alg_action, grh_inner_at]
---

## Statement

A form is tested if it is orthogonal to the intersection of the group-algebra action's image, the specified Hecke operator's kernel, and the chosen subspace, at every eligible finite place.

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md) and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$, let $`r,n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. Let $`\mathcal F_V`$ be the space of [algebraic forms at auxiliary level](grh_form_v.md), that is, the complex vector space $`\mathcal A_{\kappa_O,e_O}`$ of [algebraic forms of weight](grh_level_form.md) $`(\kappa_O,e_O)`$ with level character the [auxiliary level character](grh_aux_level_char.md) $`\bar\chi_O`$, where $`e_O`$ is the [determinant exponent](grh_aux_pair_det_exp.md) of $`O`$. Fix
```math
e_0\in\mathbb C[\mathcal G^{\mathrm{ch}}_{O,r}],\qquad Z\leq_{\mathbb C}\mathcal F_V,
```
where $`\mathcal G^{\mathrm{ch}}_{O,r}`$ is the [product of general linear groups at the chosen places](grh_chosen_gl.md) of $`O`$. Write $`A_{e_0}=\rho_O(e_0)\in\mathrm{End}_{\mathbb C}(\mathcal F_V)`$ for the group algebra action, the linear extension to $`\mathbb C[\mathcal G^{\mathrm{ch}}_{O,r}]`$ of the [determinant-twisted right translation](grh_form_action.md) $`\rho_O`$. Let $`S`$ be the set of level places of $`O`$. For $`y\in \mathcal F_V`$, we say that $`y`$ is tested for $`(e_0,Z)`$ if
```math
y\text{ is tested for }(e_0,Z)
\iff
\forall w\in\Sigma_f(E)\text{ with }\overline w\ne w\text{ and }w\notin S\cup\overline S,\quad
 y\in\left(\mathrm{im}A_{e_0}\cap
 \ker\bigl(H_{O,w}(X_w)\bigr)
 \cap Z\right)^\perp,
```
where $`\Sigma_f(E)`$ is the set of finite places of $`E`$, $`\overline w`$ denotes the conjugate place, $`S\cup\overline S`$ is the conjugation closure of $`S`$, and $`\perp`$ denotes the orthogonal complement in $`\mathcal F_V`$ with respect to the [index-normalized level-form pairing](grh_inner_at.md) $`\langle\cdot,\cdot\rangle_{\mathrm{id}_{\mathbb C}}`$ for the identity automorphism of $`\mathbb C`$. Here $`X_w=X_O(w)`$ is the [test value](grh_test_value.md) of $`O`$ at $`w`$:
```math
d=\max(|n|-|r|,0),\qquad
X_w=\left(q_w^{|r|/2}\,\chi_{a,|r|}(\varpi_w)\,q_w^{\max(d-1,0)}\right)^{-1},\qquad
q_w=\mathrm N(w),
```
where $`q_w^{|r|/2}\,\chi_{a,|r|}(\varpi_w)`$ is the [Frobenius value](grh_frob_value.md) of the [auxiliary character](grh_aux_pair_a.md) $`a=a_O`$. The scalar $`q_w`$ is viewed in $`\mathbb C`$, both subtractions defining the exponent are natural-number truncated subtractions, and the inverse of zero is zero. The operator $`H_{O,w}(X_w)`$ is the [Hecke polynomial operator on auxiliary-pair forms](grh_hecke_poly_on_forms.md): the restriction to $`\mathcal F_V`$ of the supplied Hecke polynomial operator at $`X_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L39-L40)

```lean
def AuxPair.IsTested y := ∀ w hw hS,
  y ∈ ((O.groupAlgAction e₀).range ⊓ (O.heckePolyOnForms (w := w) hw hS (O.testValue w)).ker ⊓ Z)ᗮ
```
