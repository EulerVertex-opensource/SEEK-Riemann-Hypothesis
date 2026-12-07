---
type: lemma
title: "Adjoint of a split-place Hecke polynomial for the $\\sigma$-conjugate pairing"
status: draft
source:
  kind: note
depends_on: [grh_hecke_poly_op_adjoint, grh_mem_spherical_at, grh_smooth_pairing_form_translation]
uses_definitions: [grh_aux_pair_2, grh_inner_at, grh_hecke_poly_on_forms, grh_cm_type_2, grh_weil_data, grh_form_v, grh_level_places_places]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.innerAt_heckePolyOnForms"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "19-24"
---

## Statement

Let $`E`$ be a CM field with a [chosen CM type](../definitions/grh_cm_type_2.md), consisting of one complex embedding inducing each infinite place, and with [Weil data](../definitions/grh_weil_data.md). Let $`r,n`$ be finite index sets and $`O`$ an [auxiliary pair](../definitions/grh_aux_pair_2.md) over $`E`$ indexed by $`r,n`$. Let $`\sigma\in\mathrm{Aut}(\mathbb C)`$, let $`\varphi,\varphi'`$ be [level forms](../definitions/grh_form_v.md) in $`O.\mathrm{FormV}`$, and let $`X\in\mathbb C`$.

Write $`S=O.\mathrm{places}`$ for the [set of level places](../definitions/grh_level_places_places.md) and $`S\cup\overline S`$ for its conjugation closure, where $`\overline S=\{\bar v:v\in S\}`$ and the bar on places denotes CM conjugation. Let $`w`$ be a split finite place of $`E`$ with $`\bar w\ne w`$ and $`w\notin S\cup\overline S`$. Since the closure is stable under conjugation, $`\bar w`$ is also split and outside the closure, so the [Hecke polynomial operators on forms](../definitions/grh_hecke_poly_on_forms.md) are defined at both places. For the [index-normalized twisted Weyl pairing](../definitions/grh_inner_at.md) $`\langle\cdot,\cdot\rangle_\sigma`$,

```math
\bigl\langle H_{O,w}(X)\varphi,\,\varphi'\bigr\rangle_\sigma = \Bigl\langle\varphi,\,H_{O,\bar w}\bigl(\sigma^{-1}(\overline{\sigma(X)})\bigr)\varphi'\Bigr\rangle_\sigma.
```

## Proof

Unfolding the twisted Weyl pairing gives the smooth pairing of the underlying forms multiplied by the common level index $`[K_0:K_O]`$, where $`K_0`$ is the standard integral subgroup and $`K_O`$ is the level subgroup for $`O`$. The full finite adelic unitary group $`G_f`$ acts by right translation on the ambient smooth forms. The smooth pairing is $`(\sigma^{-1}\circ\mathrm{conj}\circ\sigma)`$-semilinear in its first argument and invariant under [simultaneous right translation](../assets/grh_smooth_pairing_form_translation.md).

Because $`w\notin S\cup\overline S`$, the underlying smooth forms of $`\varphi`$ and $`\varphi'`$ are both [spherical](../assets/grh_mem_spherical_at.md) at $`w`$. Apply [Hecke polynomial adjointness](../assets/grh_hecke_poly_op_adjoint.md) to these forms in the ambient representation. This moves the operator at $`w`$ to the second argument as the operator at $`\bar w`$ with parameter $`\sigma^{-1}(\overline{\sigma(X)})`$. The operators on level forms are the restrictions of the ambient operators. Multiplying both sides by $`[K_0:K_O]`$ gives the identity for the twisted Weyl pairing.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L19-L24)

```lean
lemma LevelPlaces.LevelForm.innerAt_heckePolyOnForms {E r n} [Field E] [CMType E] [WeilData E]
  [Fintype r] [Fintype n] {O : AuxPair E r n} σ φ φ' {w} (hw : _ ≠ w) hS hS' X :
  innerAt σ (O.heckePolyOnForms hw hS X φ) φ' =
  innerAt σ φ (O.heckePolyOnForms (star_injective.ne hw) hS' (σ.symm (star (σ X))) φ') := by
  simpa [innerAt] using! heckePolyOp_adjoint hw _ (mem_sphericalAt _ hS) (mem_sphericalAt _ hS)
    (smoothPairing_formTranslation _) _
```
