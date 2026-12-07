---
type: definition
title: "Product sign vector on a pair of index types"
status: draft
depends_on: [grh_pair_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "homSigns"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "238-238"
  statement_hash: "a8bacd807323"
  proof_hash: "f554ec1a79bd"
---

## Statement

Let $`n`$ and $`n'`$ be sets, and let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$ be sign vectors, where $`\mathbb Z^\times=\{-1,1\}`$ is the multiplicative group of integer units. We write $`s'\otimes s`$ for the sign vector $`n'\times n\to\mathbb Z^\times`$ defined, for each $`(i,j)\in n'\times n`$, by

```math
(s'\otimes s)(i,j)=1\cdot s'(i)\cdot s(j)=s'(i)s(j).
```

The index sets may be empty or infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L238-L238)

```lean
/-- For sign vectors s on n and s′ on n′, the sign vector on n′ × n given by the products
s′(i)s(j). -/
abbrev homSigns s s' := (pairSign 1 s' s : n' × n → _)
```
