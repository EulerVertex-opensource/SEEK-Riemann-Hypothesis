---
type: lemma
title: "Adelic unitary transport of rational vectors"
status: draft
source:
  kind: note
depends_on: [grh_exists_eq_move]
uses_definitions: [grh_space_rat_vectors, grh_g_mat, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_mapsTo_ratVectors"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "129-131"
  statement_hash: "fb1f6c1dc2ff"
  proof_hash: "884cf5f65210"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and suppose $`E`$ is equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$ a sign function. Write $`\mathbb A_E`$ for the adele ring and $`\iota\colon E\to\mathbb A_E`$ for the diagonal embedding determined by the chosen embeddings. Use $`\iota`$ entrywise on matrices and vectors. Let $`J_{s,\mathbb A}`$ be the standard adelic Gram matrix with component $`\mathrm{diag}(s)`$ at each infinite place and the identity matrix at the finite adeles. Let $`W`$ and $`V`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, so each $`T\in\{W,V\}`$ has a matrix $`J_T`$ over $`E`$ and a frame $`x_T\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x_T^*\iota(J_T)x_T=J_{s,\mathbb A}`$. Its [rational vectors](../definitions/grh_space_rat_vectors.md) in standard adelic coordinates form the set $`R_T=\{x_T^{-1}\iota(y):y\in E^n\}`$. Then there exists $`g\in G(E,s)`$ such that for every $`\gamma\in\mathbb A_E^n`$, if $`\gamma\in R_V`$, then $`g\cdot\gamma\in R_W`$. Here $`G(E,s)`$ is the adelic unitary group for $`J_{s,\mathbb A}`$, and $`g\cdot\gamma`$ is left multiplication of the column vector $`\gamma`$ by the adelic matrix of $`g`$.

## Proof

The Weil datum makes $`E`$ stably unramified, so Landherr's theorem for Hermitian spaces with adelic points gives $`a\in\mathrm{GL}_n(E)`$ and $`g\in G(E,s)`$ with $`x_V=\iota(a)^{-1}x_Wg`$, that is $`g=x_W^{-1}\iota(a)x_V`$. For $`\gamma=x_V^{-1}\iota(y)`$ with $`y\in E^n`$ one then has $`g\cdot\gamma=x_W^{-1}\iota(a)\iota(y)=x_W^{-1}\iota(ay)\in R_W`$, since $`\iota`$ is a ring homomorphism.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L129-L131)

```lean
/-- For two spaces V, W with the same signs, some element g of the adelic unitary group G
carries the rational vectors of V (in standard adelic coordinates) into those of W. -/
lemma Space.exists_mapsTo_ratVectors : ∃ g : G E s, ∀ γ ∈ V.ratVectors, g • γ ∈ W.ratVectors :=
  (W.exists_eq_move V).elim
  (.imp fun | _, e, _, ⟨y, rfl⟩ => ⟨· *ᵥ y, by simp [e.2, mat, RingHom.map_mulVec]⟩)
```
