---
type: lemma
title: "Realizing inverse Frobenius powers at a prescribed valuation"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_law, lib_decomposition_inertia_algebraic_closure, grh_exists_frob_inv_eq_local_artin, grh_decomp_group_spec]
uses_definitions: [grh_local_artin, grh_uniformizer_2, grh_is_pro_galois, grh_is_frob_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.exists_localArtin_eq"
  module: "Lib.ClassField.Local.ArtinMapAtPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Local/ArtinMapAtPlace.lean"
  lines: "146-159"
  statement_hash: "fc3d69be7a8b"
  proof_hash: "5413475f8313"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`\Gamma`$ be a topological group acting on $`\Omega`$ by field automorphisms such that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, the action exhibits $`\Gamma`$ as its Galois group, $`\Gamma`$ is compact and totally disconnected, and the stabilizer of each element of $`\Omega`$ is open.

Let $`w`$ be a finite place of $`K`$, with residue field cardinality $`q_w`$, and let $`A`$ be a valuation subring of $`\Omega`$ lying over $`w`$. This means that an element of $`\mathcal O_K`$ maps into the maximal ideal $`\mathfrak m_A`$ of $`A`$ exactly when it belongs to the prime ideal of $`w`$. Write $`D=\mathrm{Stab}_\Gamma(A)`$ and let $`[s]`$ denote the class of $`s\in D`$ in the topological abelianization $`D^{\mathrm{ab}}`$. Let $`R=\mathrm{Art}_{K_w,A}\colon K_w^\times\to D^{\mathrm{ab}}`$ be the [local Artin homomorphism](../definitions/grh_local_artin.md). Write $`v`$ for the normalized multiplicative valuation on $`K_w`$, with $`v(\pi)=\exp(-1)`$ for a uniformizer $`\pi`$. Here $`\exp(m)`$ is the value indexed by $`m`$ in the multiplicative copy of $`\mathbb Z`$ with zero adjoined.

Take $`q\in\mathbb N`$ and $`g\in\Gamma`$. Suppose that $`g^{-1}`$ stabilizes $`A`$ and that $`g^{-1}\cdot a\equiv a^q\pmod{\mathfrak m_A}`$ for every $`a\in A`$. For each $`n\in\mathbb N`$ satisfying $`q=q_w^n`$, there exists $`x\in K_w^\times`$ such that

```math
v(x)=\exp(-n)\qquad\text{and}\qquad R(x)=[g].
```

The class $`[g]`$ is defined because $`g^{-1}\in D`$ implies $`g\in D`$. For $`n=0`$, the residue action in the hypothesis is the identity and the required valuation is $`1`$.

## Proof

By [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), the norm residue symbol maps $`\mathcal O_{K_w}^\times`$ onto the inertia group of $`K_w^{\mathrm{ab}}/K_w`$. Item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ identifies $`D`$ with $`\mathrm{Gal}(\overline{K_w}/K_w)`$ compatibly with the valuation rings, so this inertia group corresponds to the image of the inertia subgroup $`I_A`$ in $`D^{\mathrm{ab}}`$. By the relation recorded in [The Local Artin Map at a Finite Place](../definitions/grh_local_artin.md), $`R`$ is the norm residue symbol followed by inversion, which preserves this subgroup. Hence $`R(\mathcal O_{K_w}^\times)`$ is the image of $`I_A`$ in $`D^{\mathrm{ab}}`$.

Let $`\pi`$ be a uniformizer of $`K_w`$. By [The Local Artin Symbol of a Uniformizer Is the Class of an Inverse Arithmetic Frobenius](grh_exists_frob_inv_eq_local_artin.md), there is $`s\in D`$ with $`s(a)\equiv a^{q_w}\pmod{\mathfrak m_A}`$ for all $`a\in A`$ and $`R(\pi)=[s^{-1}]`$. Since $`g^{-1}\in D`$, also $`g\in D`$. On the residue field of $`A`$, $`s^n`$ acts as $`a\mapsto a^{q_w^n}=a^q`$ and $`g`$ acts as the inverse of this bijection, so $`gs^n`$ acts trivially and lies in $`I_A`$. Choose $`u\in\mathcal O_{K_w}^\times`$ with $`R(u)=[gs^n]`$ and put $`x=\pi^nu`$. Then $`v(x)=\exp(-n)`$ and, since $`D^{\mathrm{ab}}`$ is abelian,
```math
R(x)=[s^{-1}]^n\,[gs^n]=[g].
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Local/ArtinMapAtPlace.lean#L146-L159)

```lean
/-- For A lying over w, if s in the decomposition group acts on residues as the (N w)^n-th
power, n ≥ 0, then its class is the local Artin symbol of some x ∈ K_w^× of order −n. -/
lemma exists_localArtin_eq {q g} (hs : IsFrob A q g⁻¹) (n : ℕ) (e : q = w.q ^ n := by simp) : ∃ x,
    v x.1 = exp (-↑n) ∧ localArtin Γ A w x = ⟦⟨g, inv_mem_iff.1 hs.1⟩⟧ := by
  obtain ⟨⟨_, ⟨q⟩⟩, φ, hφ, H⟩ := h.decompGroup_spec Γ,
    h.exists_frob_inv_eq_localArtin (Γ := Γ) (v_uniformizer w)
  exact (mem_of_forall_abelianLift (H := .map _ (.map _ _)) ((isCompact_idelesUnitOff_empty.image
    (by fun_prop)).image (continuous_hom_locField_units _)).isClosed ⟦⟨_, inv_mem hs.1⟩ * φ ^ n⟧
    fun χ hχ ↦ have ⟨ψ, ⟨hψ, k⟩, _⟩ := existsUnique_unramified_char (q ▸ hφ) _
    (h.denseRange_localArtin.eq fun x ↦ (mul_mem_cancel_right (zpow_mem (by simpa [H] :
      uniformizer w ∈ ((abelianLift ψ).eqLocus _).comap _) (v x.1).log)).1
      (.trans ((h.exists_inertia_eq_localArtin (by simp [exp_neg, -inv_exp])).rec fun t a ↦ a.2 ▸ hψ
        t a.1) (hχ _ ⟨_,
      ⟨_, locIdele_mem_idelesUnitOff (by simp [exp_neg, -inv_exp]), ideleAt_locIdele ..⟩,
      rfl⟩).symm)) _ ▸
    hψ _ (hs.inv_mul (e ▸ hφ.pow n))).imp' (· * uniformizer w ^ n) (by aesop)
```
