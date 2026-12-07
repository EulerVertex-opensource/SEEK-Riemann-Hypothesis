---
type: lemma
title: "Normalized length bound for a quotient of crystalline cocycles"
status: draft
source:
  kind: note
depends_on: [grh_exists_has_jumps, grh_crys_cocycles_finrank_eq]
uses_definitions: [lib_amax_bmax, grh_is_pot_crys, grh_norm_length]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "normLength_defect_le"
  module: "New.Selmer.CrystallineRank"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/CrystallineRank.lean"
  lines: "47-56"
  statement_hash: "6b7c76bac22c"
  proof_hash: "b477cf798a5f"
---

## Statement

Let $`\ell`$ be a prime and let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ with open image. Let $`L`$ be a finite free $`O`$-module with a compatible $`\mathbb Z_\ell`$-module structure and an $`O`$-linear representation $`\rho`$ of $`\Gamma`$.

Fix $`k\in\mathbb N`$ and suppose $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md). That is, $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}L`$ is spanned over $`B_{\mathrm{cris}}`$ by elements fixed by every $`g\in\Gamma`$ with $`j(g)`$ in some neighborhood of $`1`$, where the neighborhood may depend on the element. Here $`B_{\mathrm{cris}}`$ is the project's [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) (Colmez's $`B_{\max}`$), and $`g`$ acts on the tensor product through $`j(g)`$ on $`B_{\mathrm{cris}}`$ and $`\rho(g)`$ on $`L`$. Write $`Z^1_f(L)`$ for the $`O`$-submodule of maps $`c\colon\Gamma\to L`$ for which there exists $`b\in B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}L`$ such that $`1\otimes c(g)=g\cdot b-b`$ for every $`g\in\Gamma`$.

Let $`S\subseteq (\Gamma\to L)`$ be an $`O`$-submodule and let $`y\in\mathbb R_{\ge 0}`$. If $`\mathrm{rank}_O(L)\,(2k)\le y`$ and $`\ell^k c\in S`$ for every $`c\in Z^1_f(L)`$, then

```math
\lambda_O\!\left(\mathrm{length}_O\bigl(Z^1_f(L)/(Z^1_f(L)\cap S)\bigr)\right)
\le [G_\ell:j(\Gamma)]\,y,
```

where $`\lambda_O`$ is the [normalized length](../definitions/grh_norm_length.md). The inequality is in $`[0,\infty]`$. The normalized length is the ordinary $`O`$-module length scaled by $`v(\varpi)`$ for a uniformizer $`\varpi`$ of $`O`$, where $`v(\ell)=1`$ and infinite length is sent to $`\infty`$.

## Proof

Put $`A=\mathbb Z_\ell`$, $`Z=Z^1_f(L)`$, and $`d=[G_\ell:j(\Gamma)]`$. The group $`G_\ell`$ is compact and the coset space of its open subgroup $`j(\Gamma)`$ is discrete, so the coset space is finite. It contains the identity coset, hence $`d\ge 1`$.

By the finite generation of crystalline cocycles, potential crystallinity makes $`Z`$ finitely generated over $`O`$. Its ambient module $`(\Gamma\to L)`$ is torsion-free over $`O`$, since multiplication by any nonzero scalar is injective on $`L`$ and therefore injective pointwise on maps to $`L`$. Thus $`Z`$ is torsion-free. Since $`O`$ is a discrete valuation ring, $`Z`$ is finite free over $`O`$.

Both $`L`$ and $`Z`$ are finite free over $`A`$, by expanding their $`O`$-bases using an $`A`$-basis of $`O`$. Apply [the multiset of Hodge–Tate jumps of a potentially crystalline representation](grh_exists_has_jumps.md) to $`\rho`$ viewed as a $`\mathbb Z_\ell`$-linear representation by restriction of scalars and the canonical map $`A\to\mathbb C_\ell`$. This gives a multiset $`J`$ of Hodge–Tate jumps of cardinality $`\mathrm{rank}_A L`$. Let $`m`$ count the negative entries of $`J`$ with multiplicity. The [Bloch–Kato rank formula for crystalline cocycles](grh_crys_cocycles_finrank_eq.md) gives

```math
\mathrm{rank}_A Z=\mathrm{rank}_A L+d m
\le (1+d)\mathrm{rank}_A L
\le 2d\mathrm{rank}_A L,
```

where the first inequality uses $`m\le |J|`$ and the second uses $`d\ge1`$. For each of $`Z`$ and $`L`$, its $`A`$-rank is its $`O`$-rank times $`\mathrm{rank}_A O`$. This common factor is positive because $`O`$ is a nonzero finite free $`A`$-module. Cancelling it gives $`\mathrm{rank}_O Z\le 2d\mathrm{rank}_O L`$.

The hypothesis on $`S`$ gives $`\ell^kZ\subseteq Z\cap S`$, so the identity on $`Z`$ induces a surjection $`Z/\ell^kZ\twoheadrightarrow Z/(Z\cap S)`$. Length cannot increase under a surjection, and normalization is monotone. An $`O`$-basis of $`Z`$ identifies $`Z/\ell^kZ`$ with a direct sum of $`\mathrm{rank}_O Z`$ copies of $`O/\ell^kO`$. The ordinary length of each copy is the discrete additive valuation of $`\ell^k`$. Normalizing multiplies by $`v(\varpi)`$, so each copy has normalized length $`v(\ell^k)=k`$, since $`v(\ell)=1`$. This also gives length zero when $`k=0`$, as the quotient is then zero. By additivity and the rank bound,

```math
\lambda_O\!\left(\mathrm{length}_O\bigl(Z/(Z\cap S)\bigr)\right)
\le k\mathrm{rank}_O Z
\le d\,\bigl(\mathrm{rank}_O L\,(2k)\bigr)
\le d y.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/CrystallineRank.lean#L47-L56)

```lean
/-- Let L be potentially crystalline, ℓ^k Z_f(L) ⊆ S for a submodule S, and 2k·rank L ≤ y. Then
Z_f(L) modulo Z_f(L) ∩ S has normalised length at most y times the index of j(Γ) in the
absolute Galois group of ℚ_ℓ. -/
lemma normLength_defect_le {k : ℕ} (hT : IsPotCrys L.ρ) {S} {y : NNReal} (hk :
  finrank O L * (2 * k) ≤ y) (h : ∀ c ∈ crysCocycles L.ρ, (ℓ : ↑O) ^ k • c ∈ S) :
  O.normLength (relLength (crysCocycles L.ρ) S) ≤ 𝒥.toGp.range.index * y := by
  obtain ⟨_, K, r, H⟩ := fg hT, hT.exists_hasJumps (ρ := overZp _) _
  grw [relLength, length_le_of_surjective _ (factor_surjective ((span_smul_eq {(ℓ : ↑O) ^ k}
    ⊤).trans_le ?_)), ← (quotTensorEquivQuotSMul ..).length_eq, (equivFinsuppOfBasisRight (finBasis
    ..)).length_eq, ← hk] <;> simp_all [set_smul_le_iff, submoduleOf]
  exact_mod_cast le_of_mul_le_mul_left (by grw [← mul_assoc, finrank_mul_finrank, (finrank_eq hT
    H).2, countP_le_card, r, ← one_add_mul, Nat.one_le_of_lt (toGp.range.quotient_finite_of_isOpen
    𝒥.2.1).card_pos, ← finrank_mul_finrank _ O]; linarith!) (finrank_pos : _ < finrank ℤ_[ℓ] O)
```
