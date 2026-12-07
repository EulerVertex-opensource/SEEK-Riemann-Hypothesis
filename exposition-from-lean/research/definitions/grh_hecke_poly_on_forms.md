---
type: definition
title: "Hecke polynomial operator on auxiliary-pair forms"
status: draft
depends_on: [grh_form_v, grh_hecke_poly_eval, grh_hecke_poly_op, grh_cm_type_2, grh_aux_pair_2, grh_level_form, grh_aux_level, grh_aux_level_char, grh_aux_pair_det_exp, grh_hecke_split, grh_hecke_gl, grh_alg_form, grh_fin_place, grh_level_places_places, grh_place_at]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AuxPair.heckePolyOnForms"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "167-170"
  statement_hash: "af986e32fa60"
  proof_hash: "478dcdff297c"
uses_definitions: [grh_aux_pair_kappa]
---

## Statement

For a CM number field $`E`$ with a [CM type](grh_cm_type_2.md), finite index sets $`r,n`$, an [auxiliary pair](grh_aux_pair_2.md) $`O`$ for $`E`$, $`r`$, $`n`$, and a finite place $`w`$ distinct from its complex conjugate and lying outside the conjugation closure $`S\cup\overline S`$ of the set $`S`$ of level places of $`O`$, this definition assigns to each $`X\in\mathbb C`$ the following complex-linear endomorphism of $`\mathcal F_V`$.

Put $`d=|n|`$, $`q_w=\mathrm N(w)`$, and let
```math
F=\mathcal F_V=\mathcal A_{\kappa_O,e_O}\qquad\bigl(\text{level }K_O,\ \text{level character }\bar\chi_O\circ\mathrm{red}|_{K_O}\bigr)
```
be the space of [algebraic forms at auxiliary level](grh_form_v.md), that is, of [algebraic forms of weight](grh_level_form.md) $`(\kappa_O,e_O)`$, where $`\kappa_O`$ is the [mixed weight](grh_aux_pair_kappa.md) and $`e_O`$ is the [determinant exponent](grh_aux_pair_det_exp.md) of $`O`$. Let $`\mathrm{red}`$ denote componentwise reduction at the level places on the standard integral subgroup of $`U(I_n)(\mathbb A_{E,f})`$. The adelic level is $`K_O=\mathrm{red}^{-1}(\bar K_{O,u_O})`$, where $`\bar K_{O,u_O}`$ is the [auxiliary level subgroup](grh_aux_level.md) in the product of residue-field groups and $`u_O`$ is the injection of $`O`$. The [auxiliary level character](grh_aux_level_char.md) $`\bar\chi_O`$ is defined on $`\bar K_{O,u_O}`$, so its pullback along $`\mathrm{red}|_{K_O}`$ is the character on $`K_O`$. Let $`\pi=R_{\kappa_O,e_O}`$ be the right translation on algebraic forms of weight $`(\kappa_O,e_O)`$ and let $`T_{w,i}=T^{\pi}_{w,i}=(\pi\circ\iota_w)(T_i)`$ be the ambient [Hecke operator at the split place](grh_hecke_split.md) $`w`$, given by the [local Hecke operator for the general linear group](grh_hecke_gl.md) through the split-place embedding $`\iota_w`$. We write $`H_{O,w}(X)`$ for the restriction of the [Hecke polynomial operator](grh_hecke_poly_op.md) $`\mathcal H_{\pi,w}(X)`$ to $`F`$:
```math
H_{O,w}(X)
=\left.\left(\sum_{i=0}^{d}(-X)^i q_w^{\binom{i}{2}}T_{w,i}\right)\right|_F
\in\mathrm{End}_{\mathbb C}(F).
```
The restriction has both domain and codomain $`F`$. The index set includes $`0`$ and $`d`$; $`q_w`$ is viewed in $`\mathbb C`$, and $`\binom{i}{2}`$ is the natural-number binomial coefficient, equal to zero for $`i=0,1`$. The set $`S`$ is the range of the place family of $`O`$, and its conjugation closure consists of those places and their complex conjugates.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L167-L170)

```lean
def heckePolyOnForms (X : ℂ) : Module.End ℂ O.FormV :=
  (heckePolyOp (algFormRep ..) hw X).restrict fun _ h ↦ have := (heckeSplit_mem_levelSpace
    hw · (LevelPlaces.LevelForm.mem_sphericalAt ⟨_, h⟩ hS) levelOf_le_Kf h)
  by simp [heckePolyOp, heckePolyEval, sum_mem, Submodule.smul_mem, *]
```
