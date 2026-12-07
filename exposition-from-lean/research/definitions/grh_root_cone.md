---
type: definition
title: "Root cone of a doubled Harish-Chandra parameter"
status: draft
depends_on: [grh_hc_param_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.rootCone"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "233-233"
  statement_hash: "09da4b24be18"
  proof_hash: "df3aae92bfff"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times=\{-1,1\}`$ be a sign assignment, and let $`l`$ be a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$. A doubled Harish-Chandra parameter $`l`$ is an arbitrary integer-valued function on $`n`$. We write $`C_l`$ for its root cone, the set of integer-valued functions $`\beta`$ on $`n`$ given by

```math
C_l=\left\{\beta\colon n\to\mathbb Z\ \middle|\ \forall o\colon n\to\mathbb Z,\quad
\bigl(\forall i,j\in n,\ l(j)< l(i)\Rightarrow o(i)< o(j)\bigr)
\Rightarrow \sum_{i\in n}o(i)\beta(i)\le 0\right\}.
```

The sum is the integer dot product over all indices, with the empty sum equal to zero. A pair with $`l(i)=l(j)`$ imposes no ordering condition on $`o(i)`$ and $`o(j)`$. The sign assignment only labels the parameter, and the defining formula depends only on $`l`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L233-L233)

```lean
/-- The set of integer vectors β with ⟨o, β⟩ ≤ 0 for every integer vector o such that o_i < o_j
whenever l_i > l_j. -/
def HCParam.rootCone := {β | ∀ o, (∀ i j, l j < l i → o i < o j) → o ⬝ᵥ β ≤ (0 : ℤ)}
```
