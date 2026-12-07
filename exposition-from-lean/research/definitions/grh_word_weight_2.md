---
type: definition
title: "Weight of a List of Index Pairs"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "wordWeight"
  module: "Lib.DiscreteSeries.Rigidity.HighestVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/HighestVectors.lean"
  lines: "19-20"
  statement_hash: "952674c976f9"
  proof_hash: "c6e652d8c4c1"
---

## Statement

Let $`n`$ be any set and let $`\nu \colon n \to \mathbb{Z}`$. For a finite ordered list $`L=[(a_1,b_1),\ldots,(a_m,b_m)]`$ of pairs in $`n\times n`$, we write $`\nu+\mathrm{wt}(L)\colon n\to\mathbb{Z}`$ for the word weight, the function defined by

```math
(\nu+\mathrm{wt}(L))(i)=\nu(i)+\sum_{j=1}^{m}\bigl(\mathbf{1}_{i=a_j}-\mathbf{1}_{i=b_j}\bigr),\qquad i\in n.
```

Here $`\mathbf{1}_{i=a}`$ is the integer $`1`$ when $`i=a`$ and $`0`$ otherwise. The definition is by recursion on the list: the empty list has weight $`\nu`$, and the weight of a list with first pair $`(a,b)`$ is the weight of the remaining list plus the contribution $`\mathbf{1}_{i=a}-\mathbf{1}_{i=b}`$ of $`(a,b)`$, added pointwise. Each occurrence of a pair contributes separately.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/HighestVectors.lean#L19-L20)

```lean
/-- For a list of index pairs (a, b), the vector ν + Σ (e_a − e_b): the weight of the product of
the E_ab applied to a vector of weight ν. -/
noncomputable def wordWeight (ν : n → ℤ) :=
  List.foldr (fun (a, b) ↦ (· + (single a 1 - single b 1))) ν
```
