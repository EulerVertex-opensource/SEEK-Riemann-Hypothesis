---
type: lemma
title: "Extending compatible embeddings to an isomorphism from the complex field"
status: draft
source:
  kind: note
depends_on: [lib_extension_isomorphism_algebraically_closed, lib_extension_isomorphism_uncountable_closed]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_ringEquiv_extend"
  module: "Lib.General.LinearAlgebra.CommonEigenvectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/CommonEigenvectors.lean"
  lines: "38-47"
  statement_hash: "d404d4131c7e"
  proof_hash: "3eeb508a7798"
---

## Statement

Let $`L`$ be an algebraically closed field and $`K`$ a countable commutative ring. Assume $`|\mathbb C|=|L|`$. For all unital ring homomorphisms $`f:K\to\mathbb C`$ and $`g:K\to L`$, if $`f`$ and $`g`$ are injective, then there is a ring isomorphism $`\sigma:\mathbb C\to L`$ such that $`\sigma(f(a))=g(a)`$ for every $`a\in K`$.

## Proof

Since $`f`$ is injective, $`K`$ is isomorphic to a subring of $`\mathbb C`$, so it is an integral domain. Let $`k`$ be its fraction field, which is countable. The injective maps $`f`$ and $`g`$ extend uniquely to field embeddings of $`k`$. Their images $`k_1=f(k)\subseteq\mathbb C`$ and $`k_2=g(k)\subseteq L`$ are countable subfields, and $`\sigma_0=g\circ f^{-1}\colon k_1\to k_2`$ is a field isomorphism.

The field $`L`$ is algebraically closed with $`|L|=|\mathbb C|`$, and $`k_1`$ is a countable subfield of $`\mathbb C`$. By [Isomorphisms of small subfields extend to algebraically closed fields of equal uncountable cardinality](../library/marker_model_theory/assets/lib_extension_isomorphism_uncountable_closed.md), in its form for $`\mathbb C`$, the isomorphism $`\sigma_0`$ extends to a field isomorphism $`\sigma\colon\mathbb C\to L`$. Then $`\sigma(f(a))=\sigma_0(f(a))=g(a)`$ for every $`a\in K`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/CommonEigenvectors.lean#L38-L47)

```lean
/-- Let f : K → ℂ and g : K → L be injective ring maps from a nonzero countable commutative
ring, L an algebraically closed field of the cardinality of ℂ. Then g = σ ∘ f for some
isomorphism σ : ℂ → L. -/
lemma exists_ringEquiv_extend {L K} [Field L] [IsAlgClosed L] [CommRing K] [Countable K]
    (e : #ℂ = #L) (f : K →+* ℂ) (g : K →+* L) (hf : (⇑f).Injective := by apply RingHom.injective)
    (hg : (⇑g).Injective := by apply RingHom.injective) : ∃ σ : ℂ ≃+* L, ∀ a, σ (f a) = g a := by
  algebraize [f, g]
  erw [← faithfulSMul_iff_algebraMap_injective] at *
  choose _ E using @exists_isTranscendenceBasis K
  have := f.domain_nontrivial
  use equivOfTranscendenceBasis _ _ (lift_mk_eq'.1 (by simp_all [← e, aleph0_lt_continuum,
    ↓← cardinal_eq_cardinal_transcendence_basis_of_aleph0_lt (R := K) Subtype.val])).some (E ℂ)
    (E L), fun a ↦ by erw [@IsAlgClosure.equivOfEquiv_algebraMap (s := algebraMap _ _ a)]; aesop
```
