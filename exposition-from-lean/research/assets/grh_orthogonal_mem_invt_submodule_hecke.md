---
type: lemma
title: "Hecke invariance of the orthogonal complement"
status: draft
source:
  kind: note
depends_on: [grh_gap_inst_weil_data_e, grh_mem_spherical_at, grh_gram_form_map_weight_rep, grh_smooth_pairing_form_translation, grh_hecke_poly_op_adjoint, grh_frequently_is_split_not_mem_places, grh_inner_at_eq_std_class_sum, grh_inner_at_hecke_poly_on_forms, grh_is_symmetric_tuple_proj, grh_weyl_gram_pos_def]
uses_definitions: [grh_hecke_poly_on_forms, grh_aux_pair_2, grh_form_v, grh_inner_at, grh_aux_level, grh_aux_level_char, grh_aux_pair_det_exp, grh_aux_pair_kappa, grh_class_sum, grh_cm_type_2, grh_data_2, grh_data_e, grh_denominator_le, grh_f_natural, grh_is_split_off_level, grh_is_tested, grh_level_form, grh_level_places_places, grh_num_inf_places, grh_parameters_2, grh_parameters_e, grh_place_at, grh_set_conj_closure, grh_star_stable, grh_std_class_sum, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "orthogonal_mem_invtSubmodule_hecke"
  module: "New.Selmer.HeckeStableSubspaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeStableSubspaces.lean"
  lines: "112-115"
  statement_hash: "e27c782fc150"
  proof_hash: "8d2e30c6a62c"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data over $`P`$, and put $`E=E_D`$. Let $`r`$ and $`n`$ be finite index types, let $`O`$ be an auxiliary pair in $`\mathcal{AP}(E,r,n)`$, and let $`Z`$ be a complex linear subspace of $`V=\mathcal F_V(O)`$, the space of algebraic forms on the standard definite Hermitian space $`I_n`$ with the weight, level, and character specified by $`O`$. Write $`S=\Sigma_O`$ for the set of chosen and twist places, and write $`\bar w`$ for the complex conjugate of a finite place $`w`$ of $`E`$. For each finite place $`w`$ with $`\bar w\ne w`$ and $`w\notin S\cup\{v:\bar v\in S\}`$, and for each $`X\in\mathbb C`$, let $`H_w(X)`$ be the Hecke polynomial endomorphism of $`V`$.

Assume that for every such $`w`$ and every $`X\in\mathbb C`$, $`H_w(X)(Z)\subseteq Z`$. Then for every such $`w`$ and every $`X\in\mathbb C`$, $`H_w(X)(Z^\perp)\subseteq Z^\perp`$, where orthogonality is taken with respect to the inner product on $`V`$.

## Proof

Fix a finite place $`w`$ satisfying the stated conditions and fix $`X\in\mathbb C`$. Conjugation of finite places is induced by the involution $`c`$ on $`\mathcal O_E`$ ([Definition A.115](../definitions/grh_star_stable.md)), so $`\overline{\bar w}=w`$. The exclusion $`w\notin S\cup\{v:\bar v\in S\}`$ gives both $`w\notin S`$ and $`\bar w\notin S`$. Since $`\overline{\bar w}=w`$, we also have $`\overline{\bar w}\ne\bar w`$ and $`\bar w\notin S\cup\{v:\bar v\in S\}`$. Applying the hypothesis at $`\bar w`$ and at the complex conjugate $`\bar X`$ of $`X`$ gives $`H_{\bar w}(\bar X)a\in Z`$ for every $`a\in Z`$.

We apply the adjoint identity with $`\sigma=\mathrm{id}_{\mathbb C}\in\mathrm{Aut}(\mathbb C)`$. Since $`P`$ is a parameter record ([Definition A.363](../definitions/grh_parameters_2.md)) and $`D`$ is admissible over $`P`$ (Definitions 2.11 of the paper and [A.373](../definitions/grh_data_2.md)), the field $`E=E_D=E(P,s_D)`$ is a CM number field with $`s_D\in\mathbb N`$ ([Definitions A.351](../definitions/grh_data_e.md) and [A.367](../definitions/grh_parameters_e.md)). The auxiliary pair $`O\in\mathcal{AP}(E,r,n)`$ and the form space $`V=\mathcal F_V(O)`$ use the chosen CM type on $`E`$ ([Definitions A.409](../definitions/grh_aux_pair_2.md), [A.411](../definitions/grh_form_v.md), and [A.96](../definitions/grh_cm_type_2.md)). Its embeddings extend $`K_P\subseteq\mathbb C`$ via the chosen embedding used in Definitions 2.10 of the paper and [A.448](../definitions/grh_f_natural.md). Applying [Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md) to $`(P,s_D)`$ gives the Weil datum $`\mathcal W_E`$ on $`E`$ of [Definition A.85](../definitions/grh_weil_data.md).

The index types $`r`$ and $`n`$ are finite. By [Definitions A.411](../definitions/grh_form_v.md) and [A.416](../definitions/grh_hecke_poly_on_forms.md), the space $`V`$ is

```math
V=\mathcal F_V(O)=\mathcal A_O\bigl(\bar K^{\mathrm{aux}}(\mathsf P_O,u_O),\bar\chi_O,\kappa_O,e_O\bigr).
```

The level and weight data are described in [The finite-place family on the disjoint union of chosen and twist indices](../definitions/grh_place_at.md), [Auxiliary level subgroup at chosen and twist places](../definitions/grh_aux_level.md), [Auxiliary level character from twist-place block determinants](../definitions/grh_aux_level_char.md), [Mixed weight of an auxiliary pair](../definitions/grh_aux_pair_kappa.md), and [Definition A.410](../definitions/grh_aux_pair_det_exp.md). Thus $`V`$ is the level-form space $`O.\mathrm{FormV}`$ on $`I_n`$ (see Algebraic forms of weight $`(\kappa,e)`$ with a prescribed level character [↗](../definitions/grh_level_form.md)). The inner product on $`V`$, as in [Definitions A.532](../definitions/grh_denominator_le.md) and [A.531](../definitions/grh_is_tested.md) and [Lemma A.530](grh_is_symmetric_tuple_proj.md), is the [Index-normalized twisted Weyl pairing on level forms](../definitions/grh_inner_at.md) $`\langle\cdot,\cdot\rangle_{\mathrm{id}}`$ at $`\sigma=\mathrm{id}_{\mathbb C}`$.

Write $`S=\Sigma_O=O.\mathrm{places}`$ for the set of chosen and twist places of $`O`$ ([Definitions A.409](../definitions/grh_aux_pair_2.md) and [A.416](../definitions/grh_hecke_poly_on_forms.md) and [Set of finite places occurring in the level data](../definitions/grh_level_places_places.md)). Since conjugation on finite places is an involution, $`\{v:\bar v\in S\}=\overline S`$, and the exclusion in the statement is equivalent to $`w\notin S\cup\overline S`$ (see [Conjugation closure of a set of finite places of a CM field](../definitions/grh_set_conj_closure.md)). The condition $`\bar w\ne w`$ is the split-place condition (see [Lemma A.504](grh_frequently_is_split_not_mem_places.md), [Definition A.416](../definitions/grh_hecke_poly_on_forms.md), and Split finite places of $`E`$ away from the chosen places and their conjugates [↗](../definitions/grh_is_split_off_level.md)). By [Definition A.416](../definitions/grh_hecke_poly_on_forms.md), as in [Definition A.531](../definitions/grh_is_tested.md), the operators $`H_w(X)`$ and $`H_{\bar w}(\bar X)`$ on $`V`$ are $`H_{O,w}(X)`$ and $`H_{O,\bar w}(\bar X)`$. Since $`\mathrm{id}_{\mathbb C}^{-1}(\overline{\mathrm{id}_{\mathbb C}(X)})=\bar X`$, the Adjoint of a split-place Hecke polynomial for the $`\sigma`$-conjugate pairing [↗](grh_inner_at_hecke_poly_on_forms.md) at $`\sigma=\mathrm{id}_{\mathbb C}`$ gives, for every $`y,a\in V`$,

```math
\langle H_w(X)y,a\rangle=\langle y,H_{\bar w}(\bar X)a\rangle.
```

To check conjugate symmetry, specialize the [Class-sum formula for the automorphism-twisted pairing of level forms](grh_inner_at_eq_std_class_sum.md) to $`\sigma=\mathrm{id}_{\mathbb C}`$, using the [Class sum for the standard definite unitary space](../definitions/grh_std_class_sum.md) and the [Stabilizer-weighted sum over double cosets](../definitions/grh_class_sum.md). For $`u,v\in V`$, the pairing $`\langle u,v\rangle`$ is the finite-support sum over $`c\in\Gamma_{I_n,f}\backslash G_f/K_O`$ with summand

```math
(\#\Gamma_c)_{\mathbb Q}^{-1}\,\overline{u(g_c)}^{\mathsf T}G_{n,\kappa_O}v(g_c),
\qquad \Gamma_c=\Gamma_{I_n,f}\cap g_cK_Og_c^{-1}.
```

Since $`E`$ is a number field ([Definition A.351](../definitions/grh_data_e.md)), its set of infinite places $`V_E^\infty`$ is finite ([Definition A.35](../definitions/grh_num_inf_places.md)). The index type $`n`$ is finite as well, so the [Positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md) gives that $`G_{n,\kappa_O}`$ is Hermitian. Each stabilizer weight $`(\#\Gamma_c)_{\mathbb Q}^{-1}`$ is rational and hence real. Conjugating the summand therefore exchanges $`u`$ and $`v`$. The two sums have the same support of nonzero terms, and $`\langle v,u\rangle=\overline{\langle u,v\rangle}`$. If the support is infinite, both sums are zero by the finite-support sum convention.

Now take $`y\in Z^\perp`$ and $`a\in Z`$. Since $`H_{\bar w}(\bar X)a\in Z`$, the definition of $`Z^\perp`$ gives $`\langle H_{\bar w}(\bar X)a,y\rangle=0`$. Conjugate symmetry makes the right-hand side of the adjoint identity zero, so

```math
\langle H_w(X)y,a\rangle=\langle y,H_{\bar w}(\bar X)a\rangle=0.
```

Applying conjugate symmetry to the left-hand side gives $`\langle a,H_w(X)y\rangle=0`$. This holds for every $`a\in Z`$, so $`H_w(X)y\in Z^\perp`$. Thus $`H_w(X)(Z^\perp)\subseteq Z^\perp`$ for every allowed $`w`$ and $`X`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeStableSubspaces.lean#L112-L115)

```lean
lemma orthogonal_mem_invtSubmodule_hecke (hT : ∀ w hw hS X,
  Z ∈ (O.heckePolyOnForms (w := w) hw hS X).invtSubmodule) w hw hS X :
  Zᗮ ∈ (O.heckePolyOnForms (w := w) hw hS X).invtSubmodule := fun y m _ a ↦ inner_eq_zero_symm.1
  ((innerAt_heckePolyOnForms ..).trans (inner_eq_zero_symm.1 (m _ (hT _ _ (by aesop) _ a))))
```
