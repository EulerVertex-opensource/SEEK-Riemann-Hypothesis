---
type: lemma
title: "Finite-dimensional forms of level L and finiteness of their eigensystems"
status: draft
source:
  kind: note
depends_on: [grh_is_open_level_of, grh_gap_finite_form_translation_level_space]
uses_definitions: [grh_base_level, grh_space_forms, grh_level_of_2, grh_component_on, grh_forms_of_level, grh_isotypic_2]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "BaseLevel.instFiniteDimensionalComplexSubmoduleElemForallGfForallWeylIndexInfinitePlaceFstForallForallNatForallIntFormsFormsOfLevel"
  module: "Lib.LocalGL.TaylorWiles.HeckeAlgebra"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TaylorWiles/HeckeAlgebra.lean"
  lines: "16-24"
---

## Statement

**Setting.** Let $`E`$ be a CM number field with a chosen CM type, $`n`$ a finite index set, $`V`$ a pointed Hermitian space over $`E`$ on $`n`$ with all signs $`+1`$, and $`\kappa`$ a weight. Fix $`c\in\mathbb N`$ and a [base-level datum](../definitions/grh_base_level.md) $`D`$ for $`(V,\kappa,c)`$. Write $`S`$ for its finite set of places, $`Y`$ for its subspace of [algebraic modular forms](../definitions/grh_space_forms.md), and $`R`$ for finite right translation. Let $`L:J\to\Sigma_f(E)`$ be any family of finite places indexed by a finite set. Write $`K(L)`$ for the [subgroup of integral elements reducing to the identity](../definitions/grh_level_of_2.md) at every $`L(j)`$. For a finite adelic unitary element $`k`$, write $`k_{\rm on}`$ and $`k_{\rm off}`$ for its [components](../definitions/grh_component_on.md) on $`S\cup\overline S`$ and on its complement, respectively, extended by the identity elsewhere.

1. The space of [forms of level](../definitions/grh_forms_of_level.md) $`L`$ is finite-dimensional over $`\mathbb C`$. Explicitly, it is

   $`\displaystyle F_L=\{f\in Y:R(k_{\rm off})f=f\ \text{for every }k\in K(L)\}.`$

2. The set of eigensystems of level $`L`$ is finite. Its elements are the [isotypic subspaces](../definitions/grh_isotypic_2.md) $`X`$ of $`\mathcal A_\kappa(V)`$ for which $`X\cap F_L`$ contains a nonzero form. For each such $`X`$ there is a family of Hecke eigenvalues such that $`f\in X`$ exactly when $`f`$ satisfies the spherical invariance and eigenvalue equations at all but finitely many split places. Each such subspace is counted once.

## Proof

1. The base-level datum supplies an open subgroup $`K`$ and a multiplicative character $`\chi`$ on $`K`$ with $`R(k_{\rm on})f=\chi(k)f`$ for every $`f\in Y`$ and $`k\in K`$. If $`k\in K\cap K(L)`$ and $`f\in F_L`$, its off-level component fixes $`f`$. The identity $`k=k_{\rm on}k_{\rm off}`$ thus gives $`R(k)f=\chi(k)f`$. The intersection is open by [openness of the congruence level](grh_is_open_level_of.md), and its character is the restriction of $`\chi`$. Its [fixed-level character space](grh_gap_finite_form_translation_level_space.md) is finite-dimensional. The subspace $`F_L`$ is therefore finite-dimensional as well.

2. Choose $`0\ne f_X\in X\cap F_L`$ for each eigensystem. The vectors $`f_X`$ are linearly independent in the ambient space. Otherwise take a nontrivial relation $`\sum_{i=1}^r a_i f_{X_i}=0`$ with $`r`$ minimal, so every $`a_i\ne0`$ and $`r\ge2`$. Distinct isotypic subspaces have Hecke eigenvalue families that differ at infinitely many split places, since an isotypic subspace is determined by its family at all but finitely many split places. Choose a split place $`w`$ where the families of $`X_1`$ and $`X_2`$ differ and where each $`f_{X_i}`$ satisfies the spherical invariance and eigenvalue equations; this excludes only finitely many places. Pick a Hecke operator $`T`$ at $`w`$ whose eigenvalue $`t_1`$ on $`f_{X_1}`$ differs from its eigenvalue $`t_2`$ on $`f_{X_2}`$. For each $`1\le i\le r`$, let $`t_i`$ be the eigenvalue of $`T`$ on $`f_{X_i}`$. Applying $`T-t_1`$ to the relation gives $`\sum_{i\ge2}a_i(t_i-t_1)f_{X_i}=0`$, a relation with fewer terms whose coefficient $`a_2(t_2-t_1)`$ is nonzero, contradicting minimality. They are therefore linearly independent in $`F_L`$ under its inclusion. By part 1 such a family has finite index set, which gives the claimed finite enumeration.

## Formalization

[Pinned Lean source, lines 16–24](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TaylorWiles/HeckeAlgebra.lean#L16-L24)

```lean
instance : FiniteDimensional ℂ (D.formsOfLevel L) := have ⟨_, χ, o, H⟩ := D.exists_level
  .of_fg ((Finite.iff_fg.1 (V.finite_formTranslation_levelSpace κ (o.and isOpen_levelOf)
    (χ.comp (Subgroup.inclusion (inf_le_left (b := levelOf L ⊥)))))).of_le fun f h ⟨k,
    a⟩ ↦ congr(V.formTranslation κ $(k.ext (k := componentOn n D.S k
    * componentOn n (.conjClosure D.S)ᶜ k) (by simp; grind)) f).trans (.trans (by aesop) (H h.1 _)))

noncomputable instance : Fintype (D.Eigensystem L) := Set.Finite.fintype
    (LinearIndependent.of_comp (formsOfLevel L).subtype (v := (⟨_, ·.2.choose_spec.1.2⟩))
    (Isotypic.iSupIndep_val.linearIndependent _ (·.2.choose_spec.1.1) (·.2.choose_spec.2))).finite
```
