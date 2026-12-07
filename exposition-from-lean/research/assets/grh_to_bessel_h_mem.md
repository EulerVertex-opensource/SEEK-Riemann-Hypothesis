---
type: lemma
title: "The middle unitary group maps into the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_to_bessel_h, grh_middle_gram, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "toBesselH_mem"
  module: "Lib.Adelic.Poincare.MiddleGroupEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/MiddleGroupEmbedding.lean"
  lines: "24-24"
  statement_hash: "7697a455dd00"
  proof_hash: "b7c5d39e24fd"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`N\in A`$. Let $`T_N=\mathrm{diag}(I_\kappa,-N)`$ be the [middle Gram matrix](../definitions/grh_middle_gram.md) on $`A^\kappa\oplus Az`$. For every $`u\in U(I_\kappa)`$, the element $`\iota_{\mathfrak s,N}(u)`$ of $`U(J_{T_N})`$, where $`\iota_{\mathfrak s,N}`$ is the [block embedding](../definitions/grh_to_bessel_h.md) and $`J_{T_N}`$ the [split Gram matrix](../definitions/grh_split_gram.md), lies in the Bessel subgroup $`\mathsf H`$, which fixes each $`e_j`$ and $`e_j^*`$ for $`1\le j\le\varrho`$ and fixes $`z`$. Here $`U(J)`$ is the group of invertible matrices $`g`$ satisfying $`g^*Jg=J`$, with $`g^*`$ the conjugate transpose.

## Proof

In the block order $`(e_1,\ldots,e_\varrho),A^\kappa,z,(e_1^*,\ldots,e_\varrho^*)`$ the matrix of $`\iota_{\mathfrak s,N}(u)`$ is $`\mathrm{diag}(I_\varrho,u,1,I_\varrho)`$, so its columns indexed by $`e_j`$, $`e_j^*`$ and $`z`$, which are exactly the columns of floor less than $`\varrho+1`$, are identity columns.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/MiddleGroupEmbedding.lean#L24-L24)

```lean
@[simp] lemma toBesselH_mem u : toBesselH 𝔰 N u ∈ besselH := by aesop_cat
```
