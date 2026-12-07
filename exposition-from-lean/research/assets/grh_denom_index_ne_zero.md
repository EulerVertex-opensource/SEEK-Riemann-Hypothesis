---
type: lemma
title: "Nonvanishing of the denominator index in a finite product of completions"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_denom_index, grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "denomIndex_ne_zero"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "73-74"
  statement_hash: "3d5140dcc165"
  proof_hash: "f55eab622c0a"
---

## Statement

Let $`E`$ be a number field and let $`S`$ be a finite set of its finite places, corresponding to the nonzero prime ideals of the ring of integers of $`E`$. For each $`w\in S`$, let $`E_w`$ be the completion of $`E`$ at $`w`$ and let $`\mathcal O_w`$ be its ring of integers. Put $`A=\prod_{w\in S}E_w`$, the finite product of local completions, and $`O=\prod_{w\in S}\mathcal O_w`$. For every $`a\in A`$, define $`D_a=\{r\in O:ar\in O\}`$. Then the natural-number index of $`D_a`$ in the additive group of $`O`$, the [denominator index](../definitions/grh_denom_index.md) of $`a`$, satisfies

```math
[O:O\cap a^{-1}O]=[O:D_a]\ne 0.
```

The empty set of places is allowed, with the empty product interpreted as the one-element ring.

## Proof

Multiplication by $`a`$ is continuous and $`O`$ is open, so $`D_a=O\cap a^{-1}O`$ is an open subgroup of the compact group $`O`$. An open subgroup of a compact group has finite index, and this index is at least $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L73-L74)

```lean
lemma denomIndex_ne_zero (a : LocProd S) : denomIndex O a ≠ 0 :=
  isCompact_O.relIndex_ne_zero_add (isOpen_O.preimage (continuous_const_mul _))
```
