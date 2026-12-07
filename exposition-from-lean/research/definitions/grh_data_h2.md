---
type: definition
title: "The quantity h₂ of an admissible datum: the eighth power of r"
status: draft
depends_on: [grh_data_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.h₂"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "92-92"
  statement_hash: "f6a2cd128298"
  proof_hash: "20d3388d783e"
uses_definitions: []
---

## Statement

For an [admissible datum](grh_data_2.md) $`D`$ over an admissible parameter pair $`P`$, we write $`h_2`$ for the eighth power of the component $`r`$ of $`D`$ (its row rank):

```math
h_2 := r^8.
```

The exponent $`8`$ is a natural number (a monoid power). The component $`r`$ is a natural number, and $`h_2(D)=r^8\in\mathbb{N}`$ is computed by exponentiation in $`\mathbb{N}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L92-L92)

```lean
def h₂ := D.r ^ 8
```
