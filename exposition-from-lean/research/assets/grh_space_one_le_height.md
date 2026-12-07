---
type: lemma
title: "The adelic height is at least one"
status: draft
source:
  kind: note
depends_on: [grh_first_minimum_pos]
uses_definitions: [grh_space_height, grh_space_2, grh_space_move, grh_first_minimum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.one_le_height"
  module: "Lib.Adelic.CuspForms.Definite"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Definite.lean"
  lines: "25-25"
  statement_hash: "b3459f2ea8ab"
  proof_hash: "7add353bacb9"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{-1,1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V=(J,x)`$ consists of an $`n\times n`$ matrix $`J`$ over $`E`$ and an invertible $`n\times n`$ matrix $`x`$ over the adeles of $`E`$, with $`x^*J_{\mathbb A}x`$ equal to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ under the embedding determined by the chosen complex embeddings at infinity and the diagonal embedding at the finite places.

For every $`g\in G(E,s)`$, the product of the complex unitary groups of $`\mathrm{diag}(s)`$ over the infinite places and the finite adelic unitary group of the identity matrix, one has

```math
1\le \mathrm{ht}_V(g).
```

The [height](../definitions/grh_space_height.md) $`\mathrm{ht}_V(g)`$ is the reciprocal of the first minimum of the [moved space](../definitions/grh_space_move.md) $`V\cdot g=(J,xg)`$, with $`g`$ viewed as an adelic matrix. This [first minimum](../definitions/grh_first_minimum.md), denoted $`\lambda_{V\cdot g}`$, is the infimum of the set containing $`1`$ and the Euclidean norms of the archimedean components of $`(xg)^{-1}y`$ for all nonzero $`y\in E^n`$ for which $`(xg)^{-1}y`$ is integral at every finite place.

## Proof

The moved space $`V\cdot g=(J,xg)`$ is again a space for $`(E,n,s)`$, since $`g`$ preserves the standard form, so its first minimum satisfies $`0<\lambda_{V\cdot g}\le1`$ by positivity and the cap at $`1`$. Hence $`\mathrm{ht}_V(g)=\lambda_{V\cdot g}^{-1}\ge1`$ (the convention $`0^{-1}=0`$ does not arise).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Definite.lean#L25-L25)

```lean
lemma one_le_height g : 1 ≤ V.height g := by simp [height, one_le_inv₀, firstMinimum_pos]
```
