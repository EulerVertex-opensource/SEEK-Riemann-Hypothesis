---
type: lemma
title: "Generalized index as the reciprocal of the product of local norms"
status: draft
source:
  kind: note
depends_on: [lib_module_local_field]
uses_definitions: [grh_gen_index_2, grh_loc_int_2, grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "genIndex_eq_inv_prod_norm"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "123-128"
  statement_hash: "18b69afbefa4"
  proof_hash: "3eb7c0bb45bc"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. For every finite set $`S`$ of finite places of $`E`$ and every $`x=(x_w)_{w\in S}\in R=\prod_{w\in S}E_w`$, where $`E_w`$ is the completion at $`w`$, the real-valued [generalized index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_R`$ satisfies

```math
\mathrm{ind}_R(x)=\left(\prod_{w\in S}\lVert x_w\rVert_w\right)^{-1}.
```

Here $`\lVert\cdot\rVert_w`$ is the local-field norm on $`E_w`$. The real inverse is totalized by $`0^{-1}=0`$, and the empty product is $`1`$.

## Proof

The generalized index and the module of the cited result differ only in normalization: on a unit, $`\mathrm{ind}_R`$ is the reciprocal of the factor by which multiplication scales additive Haar measure, and on a non-unit it is $`0`$.

If $`x`$ is not a unit of $`R`$, then $`x_w=0`$ for some $`w\in S`$, so $`\mathrm{ind}_R(x)=0`$, and the product on the right is $`0`$, whose inverse is $`0`$ by convention.

If $`x`$ is a unit, then every $`x_w`$ is nonzero, and by [the module of multiplication on a finite product of local fields](../library/weil_basic_number_theory/assets/lib_module_local_field.md) multiplication by $`x`$ scales Haar measure on $`R`$ by $`\prod_{w\in S}\mathrm{mod}_{E_w}(x_w)`$. Here $`\mathrm{mod}_{E_w}(x_w)=q_w^{-v_w(x_w)}=\lVert x_w\rVert_w`$, the normalized absolute value. Taking the reciprocal gives the claim. For $`S`$ empty, $`R`$ is the zero ring, every element is a unit with scaling factor $`1`$, and both sides equal $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L123-L128)

```lean
lemma genIndex_eq_inv_prod_norm (x : LocProd S) : genIndex x = (∏ w, ‖x w‖)⁻¹ := by
  obtain h | ⟨u, rfl⟩ := em' (IsUnit x)
  simp_all [genIndex.map_nonunit, Pi.isUnit_iff, Finset.prod_eq_zero_iff.2]
  simpa [← distribHaarChar_mul, volume_pi_pi, genIndex_eq_inv_distribHaarChar,
    ↓genIndex_eq_inv_norm] using congr($((distribHaarChar_mul _ u⁻¹ _).trans congr(volume
    $(piMap_image_univ_pi (MulEquiv.piUnits u⁻¹ · • ·) (SetLike.coe <| LocInt ·.1)))).toReal)
```
