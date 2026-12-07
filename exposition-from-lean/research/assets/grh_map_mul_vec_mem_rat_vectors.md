---
type: lemma
title: "Rational matrices preserve rational adelic vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_data, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.map_mulVec_mem_ratVectors"
  module: "Lib.Weil.MixedModel.AdaptedSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdaptedSplitting.lean"
  lines: "30-31"
  statement_hash: "39acfa46c606"
  proof_hash: "12a5c4a92aed"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md), given at the infinite places by the chosen complex embeddings and on the finite adeles by the canonical algebra map. For any index set $`I`$, let $`E^I\subseteq\mathbb A_E^I`$ be the additive subgroup of rational adelic vectors, consisting of vectors of the form $`(\iota(a_i))_{i\in I}`$ for $`a\colon I\to E`$.

Let $`p`$ be a finite index set and $`q`$ any index set. For every matrix $`c\colon q\times p\to E`$ and every $`b\in E^p`$, the vector with $`i`$th coordinate $`\sum_{j\in p}\iota(c_{ij})b_j`$ belongs to $`E^q`$.

## Proof

Write $`b=(\iota(a_j))_j`$ with $`a\in E^p`$. Since $`\iota`$ is a ring homomorphism, $`\sum_{j\in p}\iota(c_{ij})\iota(a_j)=\iota\bigl(\sum_{j\in p}c_{ij}a_j\bigr)`$, so the vector is the image of $`ca\in E^q`$ (the empty sum being $`0`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdaptedSplitting.lean#L30-L31)

```lean
lemma Space.map_mulVec_mem_ratVectors [Fintype p] [WeilData E] c : ∀ b ∈ _root_.ratVectors E p,
  .map c toAdele *ᵥ b ∈ _root_.ratVectors E q | _, ⟨a, rfl⟩ => ⟨_, funext (toAdele.map_mulVec c a)⟩
```
