---
type: lemma
title: "An integral norm-one finite adele generating the residue units at a prime dividing π"
status: draft
source:
  kind: note
depends_on: [grh_is_split_level_pi_places, grh_n_mod_eq_one]
uses_definitions: [grh_data_n_2, grh_parameters_2, grh_data_2, grh_pi_places, grh_is_split_level, grh_loc_int_2, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_centralGen"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "173-181"
  statement_hash: "f1e143e8d539"
  proof_hash: "475b7f08c596"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) over $`P`$, and write $`E`$ for the CM field of $`D`$, $`N`$ for its [chosen prime level](../definitions/grh_data_n_2.md), and $`\pi\in\mathcal O_E`$ for its chosen algebraic integer with $`\pi\bar\pi=N`$. Let $`w\in\mathcal P_\pi`$, the [finite set of primes](../definitions/grh_pi_places.md) of $`E`$ dividing $`(\pi)`$. Write $`v_u`$ for the multiplicative valuation on the completion $`E_u`$ at a finite place $`u`$, and use a bar for the involution induced by complex conjugation on places and finite adeles.

There exists a finite adele $`\nu`$ of $`E`$ with $`\nu\bar\nu=1`$ that is integral at every finite place and satisfies $`\nu_u=1`$ for every finite place $`u`$ with $`u\ne w`$ and $`\bar u\ne w`$. For this same $`\nu`$, every $`i\in\mathbb N`$ satisfies

```math
v_w(\nu_w^i-1)<1\quad\Longrightarrow\quad (N-1)\mid i.
```

Here $`N-1`$ is the natural-number subtraction, and divisibility is in $`\mathbb N`$.

## Proof

Let $`\mathcal O_u`$ denote the valuation ring of $`E_u`$, and let $`k_w`$ be the residue field of $`\mathcal O_w`$. For the given admissible parameters $`P`$ and data $`D`$, [the chosen-level congruence](grh_n_mod_eq_one.md) gives $`N\equiv 1\pmod{N_1d}`$ for this same $`N`$, where $`N_1d`$ is the cyclotomic conductor of $`D`$. With this congruence and the given identity $`\pi\bar\pi=N`$, [the set of primes dividing](grh_is_split_level_pi_places.md) $`\pi`$ is a split level at $`N`$, so the definition of a [split level](../definitions/grh_is_split_level.md) gives $`\bar w\notin\mathcal P_\pi`$ and $`q_w=N`$. Since $`w\in\mathcal P_\pi`$, we have $`\bar w\ne w`$. The natural map $`\mathcal O_E\to k_w`$ is surjective with kernel the prime ideal $`\mathfrak p_w`$ corresponding to $`w`$, so $`k_w`$ has $`q_w=N`$ elements. Its multiplicative group $`k_w^\times`$ is cyclic and has order $`N-1`$, using item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md) for the subtraction, since its elements are precisely the nonzero elements of $`k_w`$. Choose a generator $`\xi`$ of this group.

Lift $`\xi`$ to an element $`x\in\mathcal O_w^\times`$. Indeed, the residue map onto $`k_w`$ is surjective, and a lift of a nonzero residue lies outside the maximal ideal of $`\mathcal O_w`$, so it is a unit. Let $`a=[x]_w`$ be the finite idele attached to the local unit $`x`$, with $`a_w=x`$ and $`a_u=1`$ at each $`u\ne w`$, where $`x`$ is viewed in $`E_w^\times`$. This is the component description in the component of a local idèle at its defining place and the local idèle has component one at every other finite place. Set $`\nu=a\,\overline{a^{-1}}`$, the underlying adele of the unitary element $`a/\bar a`$ by the description of its underlying value. Conjugation is an involution and respects products and inverses, so

```math
\nu\bar\nu=a(\bar a)^{-1}\bar a\,a^{-1}=1.
```

For each finite place $`u`$, write $`y\mapsto\bar y`$ also for the local map $`E_{\bar u}\to E_u`$ induced by complex conjugation. The definition of the adelic involution through the map on finite adeles induced by conjugation gives $`(\bar b)_u=\overline{b_{\bar u}}`$ for every finite adele $`b`$. Thus

```math
\nu_u=a_u\,\overline{a_{\bar u}^{-1}}.
```

Every $`a_u`$ and its inverse have valuation $`1`$. At $`u=w`$ this follows because $`x`$ is a unit of the valuation ring, and at every other place both components are $`1`$. Since complex conjugation preserves the valuation on finite-place completions, multiplicativity gives $`v_u(\nu_u)=1`$ at every $`u`$. Hence $`\nu`$ is integral everywhere by the membership criterion for the everywhere-integral finite adeles. If $`u\ne w`$ and $`\bar u\ne w`$, both components of $`a`$ in the displayed formula are $`1`$, so $`\nu_u=1`$. At $`u=w`$, the inequality $`\bar w\ne w`$ gives $`a_{\bar w}=1`$, so $`\nu_w=x`$.

Now let $`i\in\mathbb N`$ satisfy $`v_w(\nu_w^i-1)<1`$. Both $`\nu_w^i=x^i`$ and $`1`$ lie in $`\mathcal O_w`$. By the criterion for equality of residues in a valuation ring, they have equal residues in $`k_w`$. Reduction preserves powers, so $`\xi^i=1`$ in $`k_w^\times`$, since units of a field are determined by their underlying elements. The order of a group element divides every natural exponent for which its power is the identity. Since $`\xi`$ has order $`N-1`$, this proves $`(N-1)\mid i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L173-L181)

```lean
/-- For a prime w dividing π there is an integral norm-one finite adele ν, equal to 1 at all
places other than w and w̄, such that every i with ν_w^i ≡ 1 modulo w is divisible by N −
1. -/
lemma exists_centralGen : ∃ ν : unitary _, (ν.1 ∈ Ô _ ∧ ∀ u ≠ w.1, star u ≠ w → ν.1 u = 1) ∧ ∀ i,
  v (ν.1 w ^ i - 1) < 1 → D.N - 1 ∣ i := ((LocInt _).surjective_unitGroupToResidueFieldUnits
  |>.exists.1 (@IsCyclic.exists_ofOrder_eq_natCard (ResField w.1)ˣ _ _)).elim fun x h ↦
  ⟨divStar (locIdele w x), by
  simp +contextual [coe_divStar, ← map_inv, mem_Ô, ← card_ResField, mem_idelesUnitOff.1
    (locIdele_mem_idelesUnitOff (S := ∅) _), (v.mem_unitGroup_iff ..).1 x.2,
    ← D.isSplitLevel_piPlaces.2 w, ← Nat.card_units,
    ← h, (ne_of_mem_of_not_mem _ (D.isSplitLevel_piPlaces.star_notMem _ w.2)).symm]
  use fun i b ↦ orderOf_dvd_of_pow_eq_one (Units.ext (residue_eq_iff_valuation_sub_lt_one.2 b))⟩
```
