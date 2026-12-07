---
type: lemma
title: "Vanishing of a valuation-weighted sum of Frobenius character values"
status: draft
source:
  kind: note
depends_on: [grh_abelian_lift_artin_map_eq_finprod, lib_decomposition_group_onto_residue_automorphisms, lib_unramified_character_local_reciprocity]
uses_definitions: [grh_artin_map_2, grh_place_over, grh_artin_at, grh_of_base, grh_is_pro_galois, grh_ord_rat, grh_closure_place, grh_fin_place, grh_is_frob_2, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_ord_smul_frob_eq_zero"
  module: "Lib.ClassField.Global.Avatars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/Avatars.lean"
  lines: "83-100"
  statement_hash: "19c32b291a1b"
  proof_hash: "f8ec663518e4"
---

## Statement

Let $`K`$ be a number field with a chosen embedding $`\iota:K\hookrightarrow\Omega`$ into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms such that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, and $`\Gamma`$ is a compact, totally disconnected topological group for which the stabilizer of every element of $`\Omega`$ is open.

Write $`\Sigma_f`$ for the set of finite places of $`K`$, that is, the nonzero prime ideals of $`\mathcal O_K`$. For $`v\in\Sigma_f`$, let $`K_v`$ be the completion, write $`q_v=|\mathcal O_K/v|`$, and set $`\mathrm{ord}_v(x)=-\log(v_K(x))`$ for $`x\in K^\times`$, where $`v_K`$ is the multiplicative $`v`$-adic valuation and $`\log`$ reads its integer exponent. For a valuation subring $`C\subseteq\Omega`$, write $`I_C`$ for the subgroup of $`\Gamma`$ consisting of elements that stabilize $`C`$ and act trivially on its residue field. The condition that $`C`$ lies over $`v`$ means that $`\iota(a)\in\mathfrak m_C`$ if and only if $`a\in v`$ for every $`a\in\mathcal O_K`$, where $`\mathfrak m_C`$ is the maximal ideal of $`C`$. Let $`A_v`$ be the [chosen valuation subring](../definitions/grh_place_over.md) over $`v`$.

Let $`n\in\mathbb N`$ and let $`\chi:\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous group homomorphism, with discrete target, such that $`n\chi=0`$. Write $`\chi^{\mathrm{ab}}`$ for its induced character on $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$. Let $`x\in K^\times`$, write $`x_v`$ for its image in $`K_v^\times`$, and let $`x_f`$ be the diagonal finite idele attached to $`x`$. Assume $`\chi^{\mathrm{ab}}(\mathrm{Art}(x_f))=0`$, where $`\mathrm{Art}:\mathbb A_{K,f}^\times\to\Gamma^{\mathrm{ab}}`$ is the [global Artin map](../definitions/grh_artin_map_2.md). Write $`\mathrm{Art}_v:K_v^\times\to\Gamma^{\mathrm{ab}}`$ for the [local Artin homomorphism](../definitions/grh_artin_at.md).

Let $`J`$ be a finite set and let $`w:J\to\Sigma_f`$ be injective. For each $`j\in J`$, let $`C_j`$ be a valuation subring of $`\Omega`$ and $`s_j\in\Gamma`$. Assume that $`C_j`$ lies over $`w(j)`$, that $`s_j`$ stabilizes $`C_j`$ and induces $`t\mapsto t^{q_{w(j)}}`$ on its residue field, and that $`I_{C_j}\subseteq\ker\chi`$. For every $`v\notin w(J)`$, assume that at least one of the following holds.

- $`\chi^{\mathrm{ab}}(\mathrm{Art}_v(x_v))=0`$.
- There exists $`r\in\Omega^\times`$ fixed by every element of $`I_{A_v}`$ such that $`\iota(x)/r^n\in A_v^\times`$, and $`I_{A_v}\subseteq\ker\chi`$.

Then in $`\mathbb Q/\mathbb Z`$,

```math
\sum_{j\in J}\mathrm{ord}_{w(j)}(x)\,\chi(s_j)=0,
```

where the integer coefficients act by scalar multiplication. The statement allows $`n=0`$ and $`J=\varnothing`$.

## Proof

Put $`c_v=\chi^{\mathrm{ab}}(\mathrm{Art}_v(x_v))`$. For any valuation subring $`C`$ lying over $`v`$ with $`I_C\subseteq\ker\chi`$, and any arithmetic Frobenius lift $`\varphi\in\Gamma`$ at $`C`$ for the residue cardinality $`q_v`$, [the unramified local formula for the character on the local Artin map](../library/neukirch_algebraic_number_theory/assets/lib_unramified_character_local_reciprocity.md), written additively, gives

```math
c_v=-\mathrm{ord}_v(x)\,\chi(\varphi).
```

Fix $`v\notin w(J)`$. The first alternative gives $`c_v=0`$ directly. In the second alternative, choose the stated $`r`$. The subring $`A_v`$ lies over $`v`$. Write $`\mathrm{ord}_{A_v}:\Omega^\times\to\mathbb Q`$ for the [rational order normalized on the base field](../definitions/grh_ord_rat.md), which is additive on products. Since every element of $`I_{A_v}`$ fixes $`r`$, there is an integer $`k`$ with $`\mathrm{ord}_{A_v}(r)=k`$ in $`\mathbb Q`$. The unit condition on $`\iota(x)/r^n`$ means its multiplicative valuation at $`A_v`$ is $`1`$. Thus, since the normalized rational order vanishes exactly at valuation one, $`\mathrm{ord}_{A_v}(\iota(x)/r^n)=0`$. Additivity and the agreement of the rational order with the normalized finite-place order on base-field units now give

```math
0=\mathrm{ord}_{A_v}(\iota(x)/r^n)=\mathrm{ord}_{A_v}(\iota(x))-n\mathrm{ord}_{A_v}(r)=\mathrm{ord}_v(x)-nk
```

in $`\mathbb Q`$. Injectivity of $`\mathbb Z\hookrightarrow\mathbb Q`$ gives $`\mathrm{ord}_v(x)=nk`$ in $`\mathbb Z`$. Choose an arithmetic Frobenius lift $`\varphi`$ at $`A_v`$, which [exists at a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_group_onto_residue_automorphisms.md) over $`v`$. The second alternative also gives $`I_{A_v}\subseteq\ker\chi`$, so the local formula applies. Since $`n\chi(\varphi)=0`$, it gives

```math
c_v=-(nk)\,\chi(\varphi)=-k\bigl(n\chi(\varphi)\bigr)=0.
```

This proves that every local contribution outside $`w(J)`$ is zero. In the multiplicative notation of the [evaluation of characters on the global Artin map as a product of local evaluations](grh_abelian_lift_artin_map_eq_finprod.md), the support of the local factors is therefore contained in the finite set $`w(J)`$, so the finite product in that identity is the ordinary product over $`w(J)`$. In additive notation this gives

```math
0=\chi^{\mathrm{ab}}(\mathrm{Art}(x_f))=\sum_{v\in w(J)}c_v=\sum_{j\in J}c_{w(j)},
```

where the last equality uses injectivity of $`w`$. For each $`j`$, the local formula at $`C_j`$ with Frobenius lift $`s_j`$ gives $`c_{w(j)}=-\mathrm{ord}_{w(j)}(x)\,\chi(s_j)`$. Substituting and taking the additive inverse proves the result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/Avatars.lean#L83-L100)

```lean
/-- Let nχ = 0, χ(Art x) = 0, χ unramified at distinct w_j with Frobenii φ_j. At each other v
let χ(Art_v x) = 0, or χ be unramified and x/r^n a unit for some inertia-fixed r ∈ Ω^×. Then
∑_j ord_{w_j}(x)χ(φ_j) = 0. -/
lemma sum_ord_smul_frob_eq_zero {n : ℕ} {χ} (hn : n • χ = 0) {x} (hc : abelianLift χ
  (artinMap Γ (principalIdele x)) = 1) {J} [Fintype J] {w} (i : @Injective J (FinPlace K) w) {A :
  J → ClosurePlace} {s : J → Γ} (hA : ∀ j, IsPlaceOver (A j) (w j) ∧
  IsFrob (A j) (w j).q (s j) ∧ inertiaGroup Γ (A j) ≤ ker χ) (h : ∀ v ∉ range w,
  let B := placeOver v; abelianLift χ (artinAt Γ v (ideleAt v (principalIdele x))) = 1 ∨ (∃ r, B
    ((ofBase Γ Ω (.ofMul x)).1 - n • r).toMul.1 = 1 ∧ ∀ g ∈ inertiaGroup Γ B, unitsRep g r = r) ∧
    inertiaGroup Γ B ≤ ker χ) : ∑ j, -((w j).valuation K x).log • χ.1 (s j) = 0 := by
  rw [abelianLift_artinMap_eq_finprod,
    finprod_eq_prod_of_mulSupport_subset _ (mulSupport_subset_iff'.2 fun v _ ↦
    (h v (by aesop)).rec id fun ⟨⟨_, a, h⟩, c⟩ ↦ ?_) (s := .map ⟨w, i⟩ ⊤)] at hc
  simp_all [(hA _).1.abelianLift_artinAt_of_unramified χ (hA _).2.2 (hA _).2.1, ← toAdd_eq_zero]
  obtain ⟨⟨k, e⟩, _, F⟩ := v.isPlaceOver_placeOver.ordRat_int_of_inertia_fixed h,
    v.isPlaceOver_placeOver.exists_isFrob Γ
  simp [↓← v.isPlaceOver_placeOver.ordRat_eq_zero_iff, e,
    v.isPlaceOver_placeOver.ordRat_ofBase] at a
  norm_cast at a
  simpa [v.isPlaceOver_placeOver.abelianLift_artinAt_of_unramified _ c F, mul_zsmul',
    a] using! congr(k • $hn.1 _)
```
