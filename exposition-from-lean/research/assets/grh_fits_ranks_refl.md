---
type: lemma
title: "Reflexivity of the rank-fit condition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fits_ranks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FitsRanks.refl"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "107-107"
  statement_hash: "58aadf5416ca"
  proof_hash: "9c5e567e8361"
---

## Statement

Let $`\Phi`$ be a set, let $`n=(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets, and let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$. Then $`n`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$. Explicitly, for every $`\tau\in\Phi`$, one has $`|n_\tau|\le |n_\tau|`$, and $`\kappa(\tau,h)=0`$ for every $`h\in\mathbb N`$ with $`|n_\tau|< h<|n_\tau|`$.

## Proof

Clearly $`|n_\tau|\le|n_\tau|`$, and no natural number $`h`$ satisfies $`|n_\tau|< h<|n_\tau|`$, so the vanishing condition is vacuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L107-L107)

```lean
@[simp] lemma FitsRanks.refl : FitsRanks n n κ := by grind
```
