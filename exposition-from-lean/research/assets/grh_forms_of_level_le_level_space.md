---
type: lemma
title: "Right-translation invariance of base-level forms"
status: draft
source:
  kind: note
depends_on: [grh_rep_off_eq_of_mem_trivial_on, grh_inf_trivial_on_le_level_of]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_forms_of_level, grh_base_level, grh_kf, grh_trivial_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BaseLevel.formsOfLevel_le_levelSpace"
  module: "Lib.LocalGL.TaylorWiles.HeckeAlgebra"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TaylorWiles/HeckeAlgebra.lean"
  lines: "36-38"
  statement_hash: "56ced47cd857"
  proof_hash: "5f3503668ff3"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, chosen separately for each place. Let $`n`$ be a finite index type, let $`V`$ be a Hermitian space of type $`\mathrm{Space}(E,n,1)`$, with a chosen adelic point at which the Gram matrix is the identity at every place, and let $`\kappa\in\mathrm{Weight}(E)`$. Let $`c\in\mathbb N`$ and let $`B`$ be a [base-level datum](../definitions/grh_base_level.md) for $`(V,\kappa,c)`$, with finite place set $`S`$ and complex subspace $`Y`$ of the weight-$`\kappa`$ forms on $`V`$. Let $`J`$ be a finite type and $`L`$ any map from $`J`$ to the set of finite places of $`E`$, and write $`A=\mathrm{im}(L)`$.

Let $`G_f`$ be the finite adelic unitary group for the identity form, $`K_0`$ its [standard integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), and, for a set $`M`$ of finite places, $`G_f^{M}\subseteq G_f`$ the subgroup of elements whose local component is the identity at every place in $`M`$. Let $`P_L`$ be the subgroup of $`K_0`$ whose reduction at $`L(j)`$ is the identity for every $`j\in J`$. Write $`R`$ for right translation on the weight-$`\kappa`$ forms and $`R^{\mathrm{off}}_B`$ for its composition with the map that keeps the components outside $`S\cup\overline S`$ and replaces the components in $`S\cup\overline S`$ by the identity, where $`\overline S`$ is the set of conjugate places. For an action $`\sigma`$ and subgroup $`H`$, let $`\mathrm{Fix}_\sigma(H)`$ denote the vectors fixed by every element of $`H`$ under $`\sigma`$ (the level space for the trivial character). Then, for the [base-level forms](../definitions/grh_forms_of_level.md) $`\mathrm{Forms}_B(L)`$,

```math
\mathrm{Forms}_B(L)
=Y\cap\mathrm{Fix}_{R^{\mathrm{off}}_B}(P_L)
\subseteq \mathrm{Fix}_{R}\bigl(K_0\cap G_f^{A\cup S}\bigr).
```

## Proof

By the definition of $`\mathrm{Forms}_B(L)`$, a form $`f`$ in this subspace belongs to $`Y`$ and satisfies $`R^{\mathrm{off}}_B(h)f=f`$ for every $`h\in P_L`$. Take any $`k\in K_0\cap G_f^{A\cup S}`$. Since both $`A`$ and $`S`$ are contained in $`A\cup S`$, the local component of $`k`$ is the identity at every place in $`A`$ and at every place in $`S`$, by membership in the subgroup trivial on a set of places. Thus $`k\in K_0\cap G_f^{A}`$ and $`k\in G_f^{S}`$.

The [inclusion of integral elements trivial at the specified places in the congruence level](grh_inf_trivial_on_le_level_of.md), applied to the family $`L`$ and the trivial subgroup of the product of the residue-field general linear groups, gives $`K_0\cap G_f^{A}\subseteq P_L`$. Hence $`R^{\mathrm{off}}_B(k)f=f`$. Since $`k\in G_f^{S}`$, the [agreement of off-level and full right translation](grh_rep_off_eq_of_mem_trivial_on.md) gives $`R^{\mathrm{off}}_B(k)=R(k)`$ as operators on the forms. Therefore $`R(k)f=f`$. This holds for every $`k\in K_0\cap G_f^{A\cup S}`$, which is the required fixed-space membership.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TaylorWiles/HeckeAlgebra.lean#L36-L38)

```lean
lemma formsOfLevel_le_levelSpace : D.formsOfLevel L ≤ levelSpace (V.formTranslation κ)
  (Kf .. ⊓ trivialOn n ↑((Set.finite_range L).toFinset ∪ D.S)) := fun _ h ⟨k, _⟩ ↦
  D.repOff_eq_of_mem_trivialOn k (by aesop) ▸ h.2 ⟨k, inf_trivialOn_le_levelOf (by aesop)⟩
```
