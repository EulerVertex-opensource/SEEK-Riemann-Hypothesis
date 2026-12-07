---
type: lemma
title: "Underlying finite adele of the level-product idele"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_idele, grh_filling_g]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.gIdele_val"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "138-138"
  statement_hash: "d1a7eeffce2c"
  proof_hash: "806f5d1b458e"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$. Let $`g_0,g_1`$ be the level primes of $`S`$ and $`g=g_0g_1\in\mathbb N`$ their [product](../definitions/grh_filling_g.md). The underlying element of the [finite idele](../definitions/grh_g_idele.md) $`g\in\mathbb A_{E,f}^{\times}`$ is the natural-number image of $`g`$ in the ring $`\mathbb A_{E,f}`$ of finite adeles of $`E`$.

## Proof

Let $`\iota\colon E\to\mathbb A_{E,f}`$ be the canonical algebra map. The filling datum requires that $`g_0`$ and $`g_1`$ be prime, so $`g`$ is nonzero in $`\mathbb N`$. Since $`E`$ has characteristic zero, its image $`g_E`$ in $`E`$ is nonzero, so $`g_E`$ is a unit of $`E`$. By the definition of the finite idele $`g`$, it is the image of this unit under the map on unit groups induced by $`\iota`$. This map on units applies $`\iota`$ to both the value and its inverse, so the underlying finite adele is $`\iota(g_E)`$. The ring homomorphism $`\iota`$ preserves natural-number multiples of the identity, hence $`\iota(g_E)`$ is the image of $`g`$ in $`\mathbb A_{E,f}`$, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L138-L138)

```lean
lemma gIdele_val : S.gIdele.1 = S.g := by simp [gIdele]
```
