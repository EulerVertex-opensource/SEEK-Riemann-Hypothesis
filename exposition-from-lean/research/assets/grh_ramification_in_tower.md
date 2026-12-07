---
type: lemma
title: "Ramification and the decomposition-group index in a tower of number fields"
status: draft
source:
  kind: note
depends_on: [lib_decomposition_inertia_in_subextension, lib_decomposition_inertia_algebraic_closure, lib_infinite_galois_theory, grh_decomp_group_spec]
uses_definitions: [grh_embedded_number_field, grh_is_pro_galois, grh_ord_rat, grh_of_base, grh_fin_place, grh_inertia_group, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.ramification_in_tower"
  module: "Lib.ClassField.Places.DecompositionLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/DecompositionLocal.lean"
  lines: "176-191"
  statement_hash: "0d13921773e8"
  proof_hash: "9025766ff556"
---

## Statement

Fix an algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`K`$ be a number field with a chosen embedding in $`\Omega`$, and let the topological group $`\Gamma`$ act on $`\Omega`$ by field automorphisms so that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. This means that $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, that $`\Omega/K`$ is Galois, and that $`\Gamma`$ is a compact, totally disconnected topological group whose point stabilizers on $`\Omega`$ are open. Let $`A`$ be a valuation subring of $`\Omega`$ and $`v`$ a finite place of $`K`$. Assume that $`A`$ lies over $`v`$, meaning that an element of $`\mathcal O_K`$ maps into the maximal ideal of $`A`$ exactly when it belongs to the prime ideal $`\mathfrak p_v`$.

Let $`U`$ be an open subgroup of $`\Gamma`$. Let $`L`$ be a number field with a chosen embedding in $`\Omega`$ such that $`U`$, with its inherited topology and action, is a profinite Galois group of $`\Omega/L`$. Equip $`L`$ with a $`K`$-algebra structure such that $`K\to L\to\Omega`$ agrees with the chosen embedding $`K\to\Omega`$. Let $`w`$ be a finite place of $`L`$ and assume that $`A`$ lies over $`w`$ in the same sense. Here finite places are nonzero prime ideals of the respective rings of integers.

Write $`D_A`$ for the decomposition group of $`A`$, its stabilizer in $`\Gamma`$, and $`I_A`$ for the inertia group, the subgroup of $`D_A`$ that acts trivially on the residue field of $`A`$. Write $`q_v`$ and $`q_w`$ for the cardinalities of the residue fields at $`v`$ and $`w`$, and let $`e`$ and $`f`$ be the ramification index and residue degree of $`\mathfrak p_w`$ over its contraction to $`\mathcal O_K`$. Then all three assertions hold:

```math
\begin{aligned}
D_A\leq U &\implies q_w=q_v\ \text{and}\ \mathrm{ord}_{L,A}=\mathrm{ord}_{K,A},\\
I_A\leq U &\implies e=1,\\
[D_A:D_A\cap U]&=ef.
\end{aligned}
```

The equality of orders is an equality of homomorphisms from $`\Omega^\times`$, written additively, to $`\mathbb Q`$. For an embedded field $`F`$, the [rational order](../definitions/grh_ord_rat.md) $`\mathrm{ord}_{F,A}`$ (the subscript $`F`$ records the base field) is the chosen homomorphism $`r`$ characterized, when such a homomorphism exists, by the following condition. For every $`\pi\in F^\times`$ that is a uniformizer for the valuation induced by $`A`$, every $`x\in\Omega^\times`$, every $`n\in\mathbb N`$, and every $`a\in\mathbb Z`$, one has $`\lvert x\rvert_A^n=\lvert \pi\rvert_A^a`$ if and only if $`nr(x)=a`$, where $`\lvert\cdot\rvert_A`$ is the multiplicative valuation attached to $`A`$ and $`\pi`$ is viewed in $`\Omega`$. The definition uses an arbitrary choice if the condition has no witness.

## Proof

We use item 4 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$, with $`\overline K=\Omega`$, an algebraic closure of $`K`$. Since $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, is compact, and has open point stabilizers, the action identifies $`\Gamma`$ with $`\mathrm{Gal}(\Omega/K)`$ as a topological group with the Krull topology. The map $`\Gamma\to\mathrm{Gal}(\Omega/K)`$ is injective. It is continuous, because the preimage of $`\mathrm{Gal}(\Omega/K(x_1,\dots,x_r))`$ is the intersection of the stabilizers of $`x_1,\dots,x_r`$. Its image is compact, hence closed, and has fixed field $`K`$, so it is all of $`\mathrm{Gal}(\Omega/K)`$ by the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md). A continuous bijection from a compact space onto a Hausdorff space is a homeomorphism. So $`\Gamma=G_K`$, and in the same way the open subgroup $`U`$, which acts by restriction and is a profinite Galois group of $`\Omega/L`$, is the subgroup $`\mathrm{Gal}(\Omega/L)`$.

As $`A`$ lies over $`v`$ and over $`w`$, its maximal ideal meets $`\mathcal O_K`$ in $`\mathfrak p_v`$ and $`\mathcal O_L`$ in $`\mathfrak p_w`$. So $`\mathfrak P=\mathfrak m_A\cap\mathcal O_L=\mathfrak p_w`$ lies over $`\mathfrak p_v`$, and $`e,f`$ are the ramification index and residue degree of $`\mathfrak p_w`$ over $`\mathfrak p_v`$. Item 4 gives $`[D_A:D_A\cap U]=ef`$ and $`[I_A:I_A\cap U]=e`$, so $`I_A\le U`$ implies $`e=1`$. If $`D_A\le U`$, it gives $`e=f=1`$ and $`q_w=\mathrm N(\mathfrak p_w)=q_v`$.

It remains to compare the rational orders when $`D_A\le U`$, so that $`e=1`$. The ring $`A\cap K`$ is the discrete valuation ring $`\mathcal O_{K,\mathfrak p_v}`$, and an element of $`K^\times`$ is a uniformiser for $`A`$ exactly when it generates its maximal ideal; likewise $`A\cap L=\mathcal O_{L,\mathfrak p_w}`$. As $`e=1`$, a uniformizer $`\pi_K`$ of $`\mathcal O_{K,\mathfrak p_v}`$ is also a uniformizer of $`\mathcal O_{L,\mathfrak p_w}`$. Uniformizers of a discrete valuation ring differ by units, so every uniformiser for $`A`$ in $`K^\times`$ or in $`L^\times`$ has the same value $`c=|\pi_K|_A`$. Both defining conditions therefore say that $`|x|_A^n=|\pi_K|_A^a`$ if and only if $`nr(x)=a`$, for all $`x\in\Omega^\times`$, $`n\in\mathbb N`$, and $`a\in\mathbb Z`$. To see that this common condition has a unique witness $`r`$, fix $`x\in\Omega^\times`$, choose a finite extension $`M/\mathbb Q`$ in $`\Omega`$ containing $`L`$ and $`x`$, and let $`v_M\colon M^\times\to\mathbb Z`$ be the normalized additive order at the prime $`\mathfrak m_A\cap\mathcal O_M`$. Since $`\pi_K`$ lies in the maximal ideal of $`A`$ and is nonzero, $`v_M(\pi_K)>0`$; set $`r(x)=v_M(x)/v_M(\pi_K)\in\mathbb Q`$. Passing to a common finite overfield scales both $`v_M(x)`$ and $`v_M(\pi_K)`$ by the same ramification index, so $`r(x)`$ is independent of $`M`$, and computing in a single $`M`$ containing $`L,x,y`$ shows that $`r`$ is a homomorphism $`\Omega^\times\to\mathbb Q`$. Moreover, $`|x|_A^n=|\pi_K|_A^a`$ is equivalent to $`n v_M(x)=a v_M(\pi_K)`$, hence to $`nr(x)=a`$, so $`r`$ satisfies the common condition. Conversely, for any witness $`r'`$ and any $`x\in\Omega^\times`$, taking $`n=v_M(\pi_K)\in\mathbb N`$ and $`a=v_M(x)\in\mathbb Z`$ gives $`|x|_A^n=|\pi_K|_A^a`$ and therefore $`v_M(\pi_K)r'(x)=v_M(x)`$, forcing $`r'(x)=r(x)`$. Since $`r`$ is the unique witness to both specifications, $`\mathrm{ord}_{L,A}=r=\mathrm{ord}_{K,A}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/DecompositionLocal.lean#L176-L191)

```lean
/-- Let U ≤ Γ be open, with field L, and A lie over v and w, of ramification index e, residue
degree f. Then [Dec(A) : U ∩ Dec(A)] = ef; Ine(A) ≤ U gives e = 1; Dec(A) ≤ U gives q_w =
q_v, ord_L = ord_K. -/
lemma ramification_in_tower (U : Subgroup Γ) [O :
  Fact U.IsOpen] {L} [Field L] [EmbeddedNumberField L]
  [IsProGalois U L Ω] [Algebra K L] [IsScalarTower K L Ω] {w : FinPlace L} (h' : IsPlaceOver A w) :
  let e := w.1.ramificationIdx (𝓞 K); (decompGroup Γ A ≤ U → w.q = v.q ∧ ordRat L A = ordRat K A) ∧
  (inertiaGroup Γ A ≤ U → e = 1) ∧ U.relIndex (decompGroup Γ A) = e * w.1.inertiaDeg (𝓞 K) := by
  obtain ⟨⟨G, ⟨a⟩⟩, ⟨π⟩⟩ := h.decompGroup_spec Γ, h.exists_uniformiser Γ,
    LiesOver.mk congr($(h.unique h'.isPlaceOver_below).1)
  obtain ⟨_, _, ⟨⟨n, ⟨q⟩⟩⟩⟩ := (G.of_finite (id ⟨U.subgroupOf _, O.1.preimage_val⟩)).2.1
  erw [← (fixedFieldOf (U.subgroupOf _)).copy_eq (fixedFieldOf (decompGroup U A)) (by aesop), a,
    (h'.decompGroup_spec U).2.1, FinPlace.q,
    h.ordRat_fixedFieldOf_decompGroup Γ, h'.ordRat_fixedFieldOf_decompGroup U,
    ← absNorm_pow_inertiaDeg v.1, Nat.pow_right_inj v.one_lt_q] at *
  cases by simpa [*, h.ordRat_ofBase, ← v.valuation_liesOver L, ramificationIdx'_eq_ramificationIdx,
    v.3] using (congrArg _ (ext (u := (ofBase Γ Ω (.ofMul π)).1)
      (IsScalarTower.algebraMap_apply ..))).trans (h'.ordRat_ofBase (Γ := U) (π.map _))
  exact ⟨(by simp_all [U.subgroupOf_eq_top.2 ·]), q ▸ by tauto⟩
```
