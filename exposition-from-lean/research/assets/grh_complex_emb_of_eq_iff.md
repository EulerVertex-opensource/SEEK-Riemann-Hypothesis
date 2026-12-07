---
type: lemma
title: "Equality of complex embeddings from local Galois automorphisms"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_padic_iso, grh_is_completion_group, grh_complex_emb_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCompletionGroup.complexEmbOf_eq_iff"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "91-94"
  statement_hash: "ce9b8a1ce55b"
  proof_hash: "247274e58247"
---

## Statement

Let $`\ell`$ be a prime natural number, let $`E`$ be a field, and let $`\Gamma`$ be a group equipped with a topology. Write $`G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$. Let $`e\colon E\to\overline{\mathbb Q}_\ell`$ be a unital ring homomorphism and $`j\colon\Gamma\to G_\ell`$ a group homomorphism. Fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Assume that $`j`$ is an open embedding and that, for every $`h\in G_\ell`$, $`h\in j(\Gamma)`$ if and only if $`h(e(x))=e(x)`$ for every $`x\in E`$. Then for every $`g,g'\in G_\ell`$,

```math
\iota_\ell^{-1}\circ g^{-1}\circ e=\iota_\ell^{-1}\circ (g')^{-1}\circ e
\quad\Longleftrightarrow\quad g(g')^{-1}\in j(\Gamma).
```

## Proof

Fix $`g,g'\in G_\ell`$. The two ring homomorphisms on the left are equal exactly when their values agree at every $`x\in E`$. Since $`\iota_\ell^{-1}`$ is injective, this is equivalent to $`g^{-1}(e(x))=(g')^{-1}(e(x))`$ for every $`x\in E`$. For each $`x`$, applying $`g`$ to both sides gives $`e(x)=(g(g')^{-1})(e(x))`$, since multiplication in $`G_\ell`$ is composition. Conversely, applying $`g^{-1}`$ to this last equality recovers the equality before applying $`g`$. Thus the two ring homomorphisms are equal exactly when $`g(g')^{-1}`$ fixes $`e(x)`$ for every $`x\in E`$. The pointwise-fixing condition in the hypothesis that $`j`$ [identifies](../definitions/grh_is_completion_group.md) $`\Gamma`$ with the open subgroup of $`G_\ell`$ fixing $`e(E)`$, applied to $`h=g(g')^{-1}`$, identifies this with $`g(g')^{-1}\in j(\Gamma)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L91-L94)

```lean
lemma IsCompletionGroup.complexEmbOf_eq_iff {E Γ} [Field E] [Group Γ] [TopologicalSpace Γ] {e :
  E →+* PadicAlgCl ℓ} {j : Γ →* Gp ℓ} [PadicIso ℓ] (hj : IsCompletionGroup e j) {g g'} :
  complexEmbOf e g = complexEmbOf e g' ↔ g * g'⁻¹ ∈ j.range := by
  simp [complexEmbOf, g.symm_apply_eq, eq_comm, RingHom.ext_iff, hj.2]
```
