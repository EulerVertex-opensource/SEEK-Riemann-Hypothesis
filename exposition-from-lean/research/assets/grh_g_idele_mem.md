---
type: lemma
title: "The level-prime product is integral at every finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.gIdele_mem"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "140-140"
  statement_hash: "fc0879a4e387"
  proof_hash: "3ece265064c0"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each of its infinite places. For every shape $`\mathfrak s`$ and every filling datum $`S`$ over $`E`$ of shape $`\mathfrak s`$, let $`g_0,g_1`$ be the level primes of $`S`$ and $`g=g_0g_1\in\mathbb N`$. Consider the [finite idele](../definitions/grh_g_idele.md) attached to $`g`$, again denoted $`g`$: the image of $`g`$, viewed as a unit of $`E`$, in the unit group of the finite adele ring $`\mathbb A_{E,f}`$. Its underlying finite adele belongs to $`\widehat{\mathcal O}_E`$, the subring of finite adeles integral at every finite place.

## Proof

The filling datum requires that $`g_0`$ and $`g_1`$ be prime natural numbers. Their product is positive, so its image in the characteristic-zero field $`E`$ is nonzero and defines a unit. By the definition of the finite idele $`g`$, the underlying finite adele is the image of this element under the canonical ring homomorphism $`E\to\mathbb A_{E,f}`$. Ring homomorphisms preserve natural-number multiples of the identity, so this finite adele is $`g`$ times the multiplicative identity of $`\mathbb A_{E,f}`$.

By definition, $`\widehat{\mathcal O}_E`$ is the intersection, over all finite places $`w`$, of the inverse images of the local integer rings $`\mathcal O_{E_w}`$ under component evaluation. Each inverse image is a subring, and hence so is the intersection. It therefore contains $`g`$ times the identity, since it contains zero and one and is closed under addition. This gives the desired membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L140-L140)

```lean
lemma gIdele_mem : ↑S.gIdele ∈ Ô E := by simp [gIdele, mul_mem]
```
