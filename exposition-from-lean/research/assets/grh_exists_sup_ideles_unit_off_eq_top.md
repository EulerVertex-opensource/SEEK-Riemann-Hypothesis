---
type: lemma
title: "Principal representatives with a common finite set of exceptional places"
status: draft
source:
  kind: note
depends_on: [lib_class_group_finite_prime_to_ideal, lib_ideles_to_ideal_class_group, grh_exists_idele_class_group_hom]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_sup_idelesUnitOff_eq_top"
  module: "Lib.ClassField.Places.AdeleNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/AdeleNorm.lean"
  lines: "61-70"
  statement_hash: "722e99e8cd23"
  proof_hash: "ffd31af14d93"
---

## Statement

Let $`K`$ be a number field and let $`R`$ be a finite set of finite places of $`K`$. For every finite set $`R'`$ of finite places of $`K`$, with $`R'=\varnothing`$ as the default, there exists a finite set $`S`$ of finite places such that $`R\subseteq S`$, $`S\cap R'\subseteq R`$, and every finite idele $`a\in\mathbb A_{K,f}^{\times}`$ can be written as $`a=x_fu`$ for some $`x\in K^{\times}`$ and $`u\in\mathbb A_{K,f}^{\times}`$ with $`|u_v|_v=1`$ for every $`v\notin S`$. Here $`|\cdot|_v`$ denotes the multiplicative valuation on the completion $`K_v`$, and $`x\mapsto x_f`$ is the diagonal homomorphism. Equivalently, the join of the principal idele subgroup $`K^\times`$ and the subgroup $`(\mathbb A_{K,f}^{\mathrm{int},S})^\times`$ of finite ideles that are local units outside $`S`$ is the whole finite idele group.

## Proof

For a finite idele $`a`$ let $`d(a)=\prod_v\mathfrak p_v^{\mathrm{ord}_v(a_v)}`$ be its divisor, as in [the ideles and the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_ideles_to_ideal_class_group.md); the archimedean components play no role, $`d`$ is a homomorphism to the group of fractional ideals, $`d(x_f)=x\mathcal O_K`$ for $`x\in K^\times`$, and $`d(u)`$ is prime to $`\mathfrak p_v`$ exactly when $`|u_v|_v=1`$.

By [finiteness of the class group and classes prime to an ideal](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md), $`\mathrm{Cl}(\mathcal O_K)`$ is finite, and, with $`\mathfrak m=\prod_{v\in R'}\mathfrak p_v`$, every ideal class contains an integral ideal prime to $`\mathfrak m`$. Choose such an ideal $`\mathfrak a_\gamma`$ for each of the finitely many classes $`\gamma`$, and let $`S`$ be the union of $`R`$ with the finitely many places dividing some $`\mathfrak a_\gamma`$. Then $`S`$ is finite and contains $`R`$, and $`S\cap R'\subseteq R`$ because no place of $`R'`$ divides any $`\mathfrak a_\gamma`$.

Let $`a`$ be a finite idele and $`\gamma`$ the class of $`d(a)`$. Then $`d(a)=x\,\mathfrak a_\gamma`$ for some $`x\in K^\times`$, so $`u=x_f^{-1}a`$ satisfies $`d(u)=\mathfrak a_\gamma`$. Hence $`|u_v|_v=1`$ for every $`v`$ not dividing $`\mathfrak a_\gamma`$, in particular for every $`v\notin S`$, and $`a=x_fu`$. This is the assertion; equivalently, the join of $`K^\times`$ and $`(\mathbb A_{K,f}^{\mathrm{int},S})^\times`$ is the whole finite idele group.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/AdeleNorm.lean#L61-L70)

```lean
/-- For finite sets R, R' of finite places there is a finite S ⊃ R, meeting R' only inside R,
such that every finite idele is a principal idele times a unit outside S. -/
lemma exists_sup_idelesUnitOff_eq_top (hR : R.Finite) (R' : _ := ∅) (h : Set.Finite R' := by simp) :
  ∃ S, S.Finite ∧ R ⊆ S ∧ (∀ v ∈ R', v ∈ S → v ∈ R) ∧ principalIdele.range ⊔ idelesUnitOff S = ⊤ :=
  exists_idele_classGroup_hom.rec fun c e ↦ by
  choose x _ _ using fun y ↦ denseRange_algebraMap_finAdele.mem_nhds ((eventually_ne_nhds (invFun c
    y).ne_zero).and (h.eventually_all.2 fun v _ ↦ (continuous_evalAt v).continuousAt (locally_const
    (by simp [isUnit_iff.1]))))
  refine ⟨_, hR.union (Set.finite_iUnion fun y ↦ finite_idele_val_ne_one (principalIdele (.mk0 (x
    y)⁻¹ ?_) * invFun c y)), ?_, ?_, top_unique fun a _ ↦ (comap_map_eq_self (e.trans_le ?_)).le ⟨_,
    mem_sup.2 ⟨_, ⟨.mk0 (x (c a)) ?_, rfl⟩, _, ?_, mul_eq_of_eq_inv_mul rfl⟩, apply_invFun_apply⟩⟩
  repeat simp_all [isUnit_iff.1, idelesUnitOff_mono, ↓sup_le_sup]
```
