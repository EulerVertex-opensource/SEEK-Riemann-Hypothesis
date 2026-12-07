---
type: lemma
title: "The generalized index of a finite idele is its inverse absolute value"
status: draft
source:
  kind: note
depends_on: [lib_module_idele_multiplication, grh_gen_index_eq_card_2]
uses_definitions: [grh_gen_index_2, grh_af]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "genIndex_eq_inv_finIdeleAbs"
  module: "Lib.Adelic.Adeles.AdelicModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdelicModulus.lean"
  lines: "48-59"
  statement_hash: "64e0d838340a"
  proof_hash: "db9c69c2f780"
---

## Statement

Let $`E`$ be a number field and let $`\mathbb A_{E,f}`$ be its ring of finite adeles. For every finite idele $`a\in\mathbb A_{E,f}^\times`$, with underlying finite adele $`\underline a`$, one has the equality in $`\mathbb R`$

```math
\mathrm{ind}_{\mathbb A_{E,f}}(\underline a)=\bigl(\lvert a\rvert_{\mathbb A_f}\bigr)^{-1}.
```

On units, the [generalised index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_{\mathbb A_{E,f}}`$ is the reciprocal of the factor by which multiplication scales additive Haar measure. The finite idele absolute value $`\lvert a\rvert_{\mathbb A_f}`$ is the adelic absolute value of the idele with finite part $`a`$ and component $`1`$ at every infinite place. Equivalently, it is the product of the local norms $`\|a_w\|_w`$ over the finite places $`w`$, with only finitely many factors different from $`1`$.

## Proof

Let $`a\in\mathbb A_{E,f}^\times`$ and let $`\mu`$ be an additive Haar measure on $`\mathbb A_{E,f}`$. By the finite-adelic case of [the scaling of adelic Haar measure by an idele](../library/weil_basic_number_theory/assets/lib_module_idele_multiplication.md), $`\mu(aX)=\prod_{w}|a_w|_w\,\mu(X)`$ for every Borel set $`X`$, the product running over the finite places, where $`|\cdot|_w=\mathrm{mod}_{E_w}`$ is the normalized absolute value, so that $`|x|_w=q_w^{-v_w(x)}`$ for a residue field of $`q_w`$ elements. This is the local norm $`\|\cdot\|_w`$ used in the finite idele absolute value, so the factor by which multiplication by $`a`$ scales additive Haar measure is $`\lvert a\rvert_{\mathbb A_f}`$, a positive real number.

The [generalised index](../definitions/grh_gen_index_2.md) differs from the module of the cited result only by normalization: on a unit it is the reciprocal of this scaling factor, and its value $`0`$ on non-units is not involved since $`\underline a`$ is a unit. Hence $`\mathrm{ind}_{\mathbb A_{E,f}}(\underline a)=\lvert a\rvert_{\mathbb A_f}^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdelicModulus.lean#L48-L59)

```lean
/-- For a finite idele a of a number field E, the inverse of the factor by which a scales
additive Haar measure on the finite adeles equals |a|⁻¹, where |a| = `finIdeleAbs` a is the
adelic absolute value. -/
lemma genIndex_eq_inv_finIdeleAbs (a : (𝔸f E)ˣ) : genIndex a.1 = (finIdeleAbs a)⁻¹ :=
  mem_of_locIdele_mem (H := (genIndex.1.comp (coeHom
  _)).eqLocus (invMonoidHom.comp _)) (isClosed_of_isOpen _ (isOpen_mono (fun _ _ ↦ .symm (by
  simp_all [Nat.card_unique, genIndex_eq_card isOpen_Ô isCompact_Ô, mem_Ô, finIdeleAbs,
  ideleAbs_eq_prod_of_v_eq_one])) (isOpen_idelesUnitOff ∅))) fun w ↦
  .trans (eq_norm_inv_of_uniformizer ((genIndex.1.comp _).comp _) (fun _ ↦ by
  erw [← card_ResField,
    ← Nat.card_congr (quotientKerEquivOfSurjective (funext (reduceAt_algebraMap w) ▸
    algebraMap_ResField_surjective w).of_comp).1, genIndex_eq_card isOpen_Ô isCompact_Ô (mem_Ô.2 _)]
  congr with
  all_goals simp_all +decide [Ideal.mem_span_singleton, Subtype.ext_iff, dvd_def, ← and_forall_ne w,
    exists_eq_mul_iff_v_le, mem_Ô.1, ← lt_mul_exp_iff_le, ← WithZero.exp_add])) (by simp)
```
