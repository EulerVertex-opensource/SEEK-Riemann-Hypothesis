---
type: lemma
title: "Positivity of the adelic height"
status: draft
source:
  kind: note
depends_on: [grh_space_one_le_height]
uses_definitions: [grh_space_height, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.height_pos"
  module: "Lib.Adelic.CuspForms.Definite"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Definite.lean"
  lines: "27-27"
  statement_hash: "b72073f975cf"
  proof_hash: "e6b548fcc11b"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`x`$ is an invertible $`n\times n`$ matrix over the adele ring of $`E`$. After embedding $`J`$ entrywise into the adeles, the Gram matrix $`x^*Jx`$ equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. For every $`g\in G(E,s)`$, the adelic unitary group for these forms, the real [height](../definitions/grh_space_height.md) $`\mathrm{ht}_V(g)`$ is strictly positive. Here the height is the reciprocal $`\lambda_{V\cdot g}^{-1}`$ of the first minimum of $`V`$ moved by $`g`$, with the minimum capped at $`1`$ and with the convention $`0^{-1}=0`$.

## Proof

Since $`E`$ is a CM number field with a chosen complex embedding inducing each infinite place, $`n`$ is finite, $`s\colon n\to\mathbb Z^\times`$, $`V`$ is a Hermitian space with a chosen adelic point for $`(E,n,s)`$, and $`g\in G(E,s)`$, all hypotheses of the lemma that [the adelic height is at least one](grh_space_one_le_height.md) hold. Applying that lemma gives $`\mathrm{ht}_V(g)\ge 1`$, and hence $`\mathrm{ht}_V(g)>0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Definite.lean#L27-L27)

```lean
@[simp] lemma height_pos g : 0 < V.height g := by grind [one_le_height]
```
