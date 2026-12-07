---
type: lemma
title: "Decomposition group of a place over v: local Galois structure, residue cardinality, and uniformisers"
status: draft
source:
  kind: note
depends_on: [lib_decomposition_inertia_in_subextension, lib_decomposition_inertia_algebraic_closure, lib_infinite_galois_theory]
uses_definitions: [grh_is_local_galois, grh_is_pro_galois, grh_is_padic_at]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.decompGroup_spec"
  module: "Lib.ClassField.Places.DecompositionLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/DecompositionLocal.lean"
  lines: "116-132"
  statement_hash: "ed8f77f28dd8"
  proof_hash: "7912dc951e0d"
---

## Statement

Setting: $`K`$ is a number field embedded in the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, with embedding $`\iota\colon K\to\Omega`$. $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$: a profinite group acting on $`\Omega`$ as $`\mathrm{Gal}(\Omega/K)`$, with open stabilisers. $`v`$ is a finite place of $`K`$, and $`A`$ is a valuation subring of $`\Omega`$ lying over $`v`$. Let $`D_A`$ be the decomposition group of $`A`$, the stabiliser of $`A`$ in $`\Gamma`$, and let $`F=\Omega^{D_A}`$ be the fixed field of $`D_A`$ in $`\Omega`$.

Then all three of the following hold.
(1) $`D_A=\mathrm{Gal}(\Omega/F)`$ is a [local Galois group](../definitions/grh_is_local_galois.md) at $`A`$. That is, $`D_A`$ acts on $`\Omega`$ as the profinite Galois group of $`\Omega/F`$. $`\Omega`$ is algebraically closed of characteristic $`0`$. Every element of $`D_A`$ stabilises $`A`$. The ring $`A\cap F`$ is a discrete valuation ring with finite residue field.
(2) The residue field of $`A\cap F`$ has exactly $`q_v=\mathrm N(\mathfrak p_v)`$ elements, the residue field cardinality at $`v`$.
(3) For every $`\pi\in K^\times`$ that is a uniformiser for $`A`$, the image of $`\pi`$ in $`F^\times`$ is a uniformiser for $`A`$ (relative to $`F`$).

## Proof

We apply [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$ to $`\overline K=\Omega`$, which is an algebraic closure of $`K`$ through $`\iota`$. Since $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, is compact, and has open point stabilizers, the action identifies $`\Gamma`$ with $`\mathrm{Gal}(\Omega/K)`$ as a topological group with the Krull topology. The map $`\Gamma\to\mathrm{Gal}(\Omega/K)`$ is injective. It is continuous, because the preimage of $`\mathrm{Gal}(\Omega/K(x_1,\dots,x_r))`$ is the intersection of the stabilizers of $`x_1,\dots,x_r`$. Its image is compact, hence closed, and has fixed field $`K`$, so it is all of $`\mathrm{Gal}(\Omega/K)`$ by the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md). A continuous bijection from a compact space onto a Hausdorff space is a homeomorphism. So $`\Gamma=G_K`$. As $`A`$ lies over $`v`$, its maximal ideal meets $`\mathcal O_K`$ in $`\mathfrak p_v`$, so the cited result applies with $`\mathcal O_w=A`$, $`\mathfrak p=\mathfrak p_v`$ and $`q=q_v`$. Then $`D_A=G_w`$, and $`F=\Omega^{D_A}`$ is the decomposition field $`Z_w`$.

(1) By item 2 of the cited result, $`D_A=\mathrm{Gal}(\Omega/F)`$. The subgroup $`D_A`$ is closed in $`\Gamma`$, so with the subspace topology it is a compact, totally disconnected topological group, and its point stabilizers are open. It acts faithfully on $`\Omega`$ with fixed field $`F`$, and $`\Omega/F`$ is Galois, since $`\Omega`$ is an algebraic closure of $`F`$ in characteristic $`0`$. So $`D_A`$ is a profinite Galois group of $`\Omega/F`$. The field $`\Omega`$ is algebraically closed of characteristic $`0`$, and every element of $`D_A`$ stabilizes $`A`$ by definition. By item 2, $`A\cap F`$ is a discrete valuation ring whose residue field has $`q_v`$ elements. Hence $`D_A`$ is a local Galois group at $`A`$.

(2) This is the statement on the residue field of $`A\cap F`$ in item 2.

(3) The ring $`A\cap K`$ is a valuation ring of $`K`$ that contains $`\mathcal O_K`$, and its maximal ideal meets $`\mathcal O_K`$ in $`\mathfrak p_v`$. So it is the discrete valuation ring $`\mathcal O_{K,\mathfrak p_v}`$. Write $`|\cdot|_A`$ for the multiplicative valuation attached to $`A`$ and for its restrictions to $`K`$ and $`F`$. An element $`\pi\in K`$ is a [uniformiser](../definitions/grh_ord_rat.md) for $`A`$ if $`|t|_A<1\iff |t|_A\le |\pi|_A`$ for every $`t\in K`$. Since $`A\cap K`$ is a discrete valuation ring, this condition holds exactly when $`\pi`$ generates its maximal ideal. Indeed, taking $`t=\pi`$ in the defining condition gives $`|\pi|_A<1`$, and every $`t`$ with $`|t|_A<1`$ then satisfies $`|t|_A\le|\pi|_A`$. The same holds for $`A\cap F`$. So a uniformiser $`\pi\in K^\times`$ for $`A`$ is a uniformizer of $`\mathcal O_{K,\mathfrak p_v}`$. By item 2 it is a uniformizer of $`A\cap F`$, that is, a uniformiser for $`A`$ relative to $`F`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/DecompositionLocal.lean#L116-L132)

```lean
/-- Let A lie over v and F be the fixed field of its decomposition group D. Then D is the
absolute Galois group of the henselian local field F, whose residue field has N v elements,
and uniformisers of K at v remain uniformisers in F. -/
lemma decompGroup_spec : IsLocalGalois (decompGroup Γ A) (fixedFieldOf (decompGroup Γ A)) A ∧
  residueCard (fixedFieldOf (decompGroup Γ A)) A = v.q ∧ ∀ {π : Kˣ}, IsUniformiser A π.1 →
  IsUniformiser A (π.map (algebraMap K (fixedFieldOf (decompGroup Γ A))).1).1 := by
  let ⟨p, _, _, j, ⟨F⟩⟩ := h.exists_isCompletionEmb Γ
  let φ := comp F.ringEquivFixedPoints.symm.toRingHom (j.restrict (fixedFieldOf (decompGroup Γ A)) _
    fun _ e ↦ (by simp [← F.4, e ·]))
  have c x : φ (Algebra.cast x) = _ := RingHom.injective _ (.trans (by aesop) (F.map_algebraMap x))
  obtain ⟨O⟩ := (by ext; simpa [← F.comap_eq, φ] using! congr(φ _ ∈ $F.valRingBelow_eq) :
    valRingBelow _ A =
    (Valued.v.comap φ).valuationSubring), (⟨(v.valuation_exists_uniformizer K).imp'
    Algebra.cast (by simp_all [v_algebraMap_eq_valuation])⟩ : (Valued.v.comap φ).IsNontrivial)
  have s : ((residue _).comp (φ.restrict _ _ O.le) ·).Surjective := (algebraMap_ResField_surjective
    v).forall.2 (⟨⟨_, algebraMap_ringOfIntegers_mem _ ·⟩, congr(residue _ ⟨$(c _), _⟩)⟩)
  have q := ker_eq_maximalIdeal _ s ▸ (quotientKerEquivOfSurjective s).1
  use ⟨(·.2), O ▸ inferInstance, .of_equiv _ q.symm⟩, card_ResField v ▸ Nat.card_congr
    q, by simp; grind [isUniformiser_iff_of_isEquiv ((isEquiv_iff_valuationSubring ..).2 O),
    v_algebraMap_eq_valuation, comap_apply, isUniformiser_iff]
```
