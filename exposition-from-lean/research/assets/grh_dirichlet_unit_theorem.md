---
type: lemma
title: "Dirichlet’s $S$-unit theorem"
status: draft
source:
  kind: note
depends_on: [lib_s_unit_theorem]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "SUnit.dirichlet_unit_theorem"
  module: "Lib.ClassField.Places.AdeleNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/AdeleNorm.lean"
  lines: "99-112"
  statement_hash: "d5dd1cb901e2"
  proof_hash: "85a55263be73"
---

## Statement

Let $`K`$ be a number field and let $`S`$ be a finite subset of its finite places, which correspond to the nonzero prime ideals of its ring of integers $`\mathcal O_K`$. Let $`U_S`$ be the subgroup of $`K^\times`$ consisting of elements whose multiplicative valuations are $`1`$ at every finite place outside $`S`$. Then $`U_S`$, written additively as a $`\mathbb Z`$-module, is finitely generated and satisfies

```math
\mathrm{rank}_{\mathbb Z} U_S+1=|S|+|V_K^\infty|.
```

Here $`V_K^\infty`$ is the set of infinite places of $`K`$: each real embedding contributes one infinite place, and each complex-conjugate pair of nonreal embeddings contributes one infinite place.

## Proof

Put $`S'=S\cup V_K^\infty`$, a finite set of places of $`K`$ that contains the archimedean places. The places outside $`S'`$ are exactly the finite places outside $`S`$, so an element $`a\in K^\times`$ lies in $`U_S`$ if and only if $`|a|_v=1`$ for every place $`v\notin S'`$. Thus $`U_S`$ is the group $`\mathcal O_{K,S'}^\times`$ of $`S'`$-units, and [Dirichlet's](../library/neukirch_algebraic_number_theory/assets/lib_s_unit_theorem.md) $`S`$-unit theorem gives $`U_S\cong\mu(K)\times\mathbb Z^{|S'|-1}`$. The group $`\mu(K)`$ of roots of unity of $`K`$ is finite, so $`U_S`$, written additively, is a finitely generated $`\mathbb Z`$-module of rank $`|S'|-1`$. Since $`S`$ consists of finite places, $`S`$ and $`V_K^\infty`$ are disjoint and $`|S'|=|S|+|V_K^\infty|`$, which gives the displayed formula.

The only difference from the cited theorem is the normalization of $`S`$: here $`S`$ contains finite places only, and the cited set is $`S\cup V_K^\infty`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/AdeleNorm.lean#L99-L112)

```lean
/-- Dirichlet's S-unit theorem: for a finite set S of finite places of K, the S-unit group is
finitely generated of rank #S + (number of infinite places) − 1. -/
lemma SUnit.dirichlet_unit_theorem (hS : S.Finite) : Module.Finite ℤ (Additive (S.unit K)) ∧
  finrank ℤ (Additive (S.unit K)) + 1 = S.ncard + Fintype.card (InfinitePlace K) := by
  obtain ⟨_, c, _, k⟩ := hS.fintype, exists_valuation_eq_exp_mul hS
  let g := (AddMonoidHom.mk' (fun (x : Additive (S.unit K)) (v : S) ↦
    (v.1.valuation K x.toMul.1).log) (by aesop)).toIntLinearMap
  have e : g.ker ≃ₗ[ℤ] _ := ((MulEquiv.subgroupCongr (H := g.ker.toAddSubgroup.toSubgroup') (by
    ext x; simp [funext_iff, g, ← @exp_inj ℤ]
    peel with v; grind [x.2 v])).trans ((subgroupOfEquivOfLe (by tauto)).trans
    ((IsDedekindDomain.integer_empty (𝓞 K) K ▸ Set.unitEquivUnitsInteger ..).trans (Units.mapEquiv
    (botEquivOfInjective Subtype.val_injective).toMulEquiv)))).toAdditive.toIntLinearEquiv
  have := (isNoetherian_of_range_eq_ker (g.ker.subtype ∘ₗ e.symm.1) g (by simp)).finite
  simp_all [← g.ker.finrank_quotient_add_finrank, g.quotKerEquivRange.finrank_eq,
    e.finrank_eq, finrank_eq, rank, add_assoc, NeZero.one_le, g.range.finrank_le.eq_of_not_lt
    (mt g.range.exists_of_finrank_lt fun ⟨z, h⟩ ↦ h c (by lia) ((k z).imp' .ofMul (by aesop)))]
```
