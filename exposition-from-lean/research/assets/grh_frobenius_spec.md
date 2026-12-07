---
type: lemma
title: "Existence of arithmetic Frobenius, density modulo inertia, and integrality"
status: draft
source:
  kind: note
depends_on: [lib_galois_group_finite_field_zhat, lib_decomposition_group_onto_residue_automorphisms, lib_infinite_galois_theory]
uses_definitions: [grh_is_local_galois, grh_inertia_group, grh_is_frob_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsLocalGalois.frobenius_spec"
  module: "Lib.ClassField.Places.LocalFrobenius"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalFrobenius.lean"
  lines: "81-105"
  statement_hash: "2005dbdb4e09"
  proof_hash: "4cdadd97180b"
---

## Statement

Let $`\Omega/K`$ be a Galois extension with $`\Omega`$ algebraically closed of characteristic zero. Let $`\Gamma`$ be a compact, totally disconnected topological group acting faithfully on $`\Omega`$ by field automorphisms with fixed field $`K`$. Assume that the stabilizer of every element of $`\Omega`$ is open in $`\Gamma`$. Let $`A`$ be a valuation subring of $`\Omega`$ preserved by every element of $`\Gamma`$. Assume that $`C=A\cap K`$, the valuation subring of $`K`$ below $`A`$ formed using the given embedding $`K\hookrightarrow\Omega`$, is a discrete valuation ring with finite residue field $`F`$. In other words, $`\Gamma=\mathrm{Gal}(\Omega/K)`$ is a [local Galois group](../definitions/grh_is_local_galois.md) at $`A`$. Write $`q=q_A=|F|`$ for the residue cardinality, let $`R`$ be the residue field of $`A`$, and let $`I_A\leq\Gamma`$ be the inertia group, consisting of the elements that act trivially on $`R`$.

There exists an arithmetic Frobenius $`\varphi\in\Gamma`$, meaning that $`\varphi(A)=A`$ and $`\overline{\varphi\cdot a}=\bar a^{\,q}`$ in $`R`$ for every $`a\in A`$. For every such $`\varphi`$, the map

```math
\mathbb N\times I_A\longrightarrow\Gamma,\qquad (n,i)\longmapsto\varphi^n i
```

has dense range, with $`n=0`$ included. Every $`x\in A`$, viewed as an element of $`\Omega`$, is integral over $`C`$.

## Proof

The existence of $`\varphi`$ is [Decomposition group surjects onto residue field automorphisms](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_group_onto_residue_automorphisms.md). Density follows from [The absolute Galois group of a finite field](../library/neukirch_algebraic_number_theory/assets/lib_galois_group_finite_field_zhat.md), and integrality from the stability of $`A`$ under $`\Gamma`$.

**Identification.** Since $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, is compact, and has open point stabilizers, the action identifies $`\Gamma`$ with $`\mathrm{Gal}(\Omega/K)`$ as a topological group with the Krull topology. The map $`\Gamma\to\mathrm{Gal}(\Omega/K)`$ is injective. It is continuous, because the preimage of $`\mathrm{Gal}(\Omega/K(x_1,\dots,x_r))`$ is the intersection of the stabilizers of $`x_1,\dots,x_r`$. Its image is compact, hence closed, and has fixed field $`K`$, so it is all of $`\mathrm{Gal}(\Omega/K)`$ by the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md). A continuous bijection from a compact space onto a Hausdorff space is a homeomorphism. Every element of $`\Gamma`$ preserves $`A`$. So in the cited result, applied to the normal algebraic extension $`\Omega/K`$, the valuation ring $`C=A\cap K`$ with residue field $`F`$ and its extension $`\mathcal O_w=A`$ with residue field $`R`$, the decomposition group $`G_w`$ is all of $`\Gamma`$.

**Existence.** Since $`|F|=q`$, the cited result gives $`\varphi\in\Gamma`$ with $`\varphi(x)\equiv x^q\pmod{\mathfrak m_A}`$ for every $`x\in A`$. As $`\varphi(A)=A`$, this $`\varphi`$ is an arithmetic Frobenius.

**Density.** Let $`r\colon\Gamma\to\mathrm{Aut}(R/F)`$ send $`\sigma`$ to the automorphism $`\bar x\mapsto\overline{\sigma x}`$. By the cited result $`R/F`$ is normal and $`r`$ is surjective, and $`\ker r=I_A`$ by the definition of the inertia group. As $`F`$ is finite and $`R/F`$ is algebraic, $`\mathrm{Aut}(R/F)=\mathrm{Gal}(R/F)`$ is a quotient of the Galois group of an algebraic closure of $`F`$ containing $`R`$, by restriction. Since $`r(\varphi)`$ is the restriction of $`x\mapsto x^q`$, the powers $`r(\varphi)^n`$ with $`n\in\mathbb Z`$ are dense in $`\mathrm{Gal}(R/F)`$ by the second cited result. The map $`r`$ is continuous for the Krull topologies, since an element fixing $`a_1,\dots,a_k\in A`$ fixes their residues. As $`\Gamma`$ is compact, $`r`$ is moreover an open map.

Let $`g\in\Gamma`$, and let $`N`$ be an open normal subgroup of $`\Gamma`$; the cosets $`gN`$ form a basis of neighborhoods of $`g`$ in the profinite group $`\Gamma`$. The set $`r(gN)`$ is open, so it contains $`r(\varphi)^n`$ for some $`n\in\mathbb Z`$. The open normal subgroup $`r(N)`$ has finite index, so $`r(\varphi)^e\in r(N)`$ for some $`e\ge1`$. Since $`r(gN)\,r(N)=r(gN)`$, we may replace $`n`$ by $`n+ke`$ for large $`k`$ and assume $`n\ge0`$. Then $`r(\varphi^n)=r(gh)`$ for some $`h\in N`$, so $`\varphi^n=ghi_0`$ with $`i_0\in I_A`$. With $`i=i_0^{-1}\in I_A`$ we get $`\varphi^ni=gh\in gN`$. Hence the products $`\varphi^ni`$ with $`n\in\mathbb N`$ and $`i\in I_A`$ are dense in $`\Gamma`$.

**Integrality.** Let $`x\in A`$. As $`\Omega/K`$ is algebraic and Galois, the minimal polynomial of $`x`$ over $`K`$ splits in $`\Omega`$, and its roots are elements $`\sigma(x)`$ with $`\sigma\in\Gamma`$. Each of them lies in $`A`$, because $`\sigma(A)=A`$. Up to sign, the coefficients of the minimal polynomial are elementary symmetric functions of these roots, so they lie in $`A\cap K=C`$. Hence $`x`$ is integral over $`C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalFrobenius.lean#L81-L105)

```lean
/-- Let Γ = Gal(Ω/K) be the absolute Galois group of a henselian local field, with valuation ring A
of Ω. An arithmetic Frobenius exists; for any such φ the products φ^n·i (n ≥ 0, i in inertia) are
dense in Γ; A is integral over A ∩ K. -/
lemma frobenius_spec {K} [Field K] [Algebra K Ω] [L : IsLocalGalois Γ K A] : (∃ φ : Γ, IsFrob A
  (residueCard K A) φ) ∧ (∀ {φ}, IsFrob A (residueCard K A) φ → DenseRange fun p : ℕ × inertiaGroup
  Γ A ↦ φ ^ p.1 * p.2.1) ∧ ∀ x : valRingBelow Ω A, IsIntegral (valRingBelow K A) x.1 := by
  let B := valRingBelow Ω A; let R := IsLocalRing.ResidueField B; let : UniformSpace B := ⊥
  let := (⟨by simp [B, mem_decompGroup_iff.1, L.4]⟩ : IsInvariantSubring Γ B.1).toMulSemiringAction
  rcases (⟨(Subtype.ext <| smul_comm · · ·.1)⟩ : SMulCommClass Γ (valRingBelow K A) B),
    continuousSMul_iff_stabilizer_isOpen (X := B).2 (isOpen_mono (by aesop_cat) <| L.1.6 ·)
  have : Algebra.IsInvariant (valRingBelow K A) B Γ :=
    ⟨fun ⟨x, _⟩ e ↦ by obtain ⟨_, ⟨⟩⟩ := L.1.1.3.1 x (congr($(e ·))); tauto⟩
  have := this.isIntegral_of_profinite
  have e {q} {g : Γ} : (∀ y : R, g • y = y ^ q) ↔ IsFrob A q g := by
    simp [IsFrob, B, R, residue_surjective.forall, L.4]
    congr!; exact residue_eq_iff_valuation_sub_lt_one
  use ⟨_, Fintype.card_eq_nat_card ▸ e.1 (congr($((stabilizerHom_surjective_of_profinite (G := Γ) _
    _ (@frobeniusAlgEquivOfAlgebraic _ _ (@.ofFinite _ L.6) R _ _ (algebra_isIntegral_of_liesOver
    ..).isAlgebraic)).choose_spec) ·))⟩, fun {φ} hφ g ↦ (@stabilizerHom_surjective_of_profinite
    (FixedPoints.subring ..) _ _ _ _ (zpowers φ).topologicalClosure _ _ _ _ _ _ _ _ _ _ _ _ _ ⟨rfl⟩
    ⟨by tauto⟩ {toRingAut _ R g with commutes' := ?_}).rec fun s hs ↦ mul_inv_cancel_left ↑s g ▸
    map_mem_closure (f := (· * _)) (by fun_prop) ((closure_range_zpow_eq_pow φ).le s.1.2)
    fun _ ⟨n, k⟩ ↦ ⟨⟨n, _, e.1 (by simpa [mul_smul, inv_smul_eq_iff] using! (congr($hs ·).symm))⟩,
    congr($k * _)⟩, (this.1 · |>.algebraMap)
  rintro ⟨a⟩; obtain ⟨⟨⟩, e⟩ := Polynomial.splits_X_pow_nat_card_sub_X.mem_range_of_isRoot
    (i := algebraMap _ R) (X_pow_card_sub_X_ne_zero _ L.6.one_lt_card)
    (by simpa [e.2 hφ] using congr(residue _ $(a.2 ⟨_, subset_closure ⟨1, rfl⟩⟩)))
  exact e ▸ congr(⟦$(smul_algebraMap g _)⟧)
```
