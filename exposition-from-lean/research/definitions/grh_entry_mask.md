---
type: definition
title: "Entrywise masking of complex matrices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "entryMask"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "63-64"
  statement_hash: "23597d305060"
  proof_hash: "2884d892b68a"
---

## Statement

Let $`I`$ be a finite index set, possibly empty, and let $`r`$ be a decidable relation on $`I`$, so that for each ordered pair $`(i,j)\in I\times I`$ it is decided whether $`r(i,j)`$ holds. We write $`M_r`$ for the entry mask, the continuous complex-linear map from $`\mathbb C^{I\times I}`$ to itself, with the product topology on the matrix space, that sends each matrix $`A`$ to the matrix defined for every $`i,j\in I`$ by

```math
(M_r(A))_{ij}=\begin{cases}
A_{ij}, & \text{if } r(i,j)\text{ holds},\\
0, & \text{otherwise}.
\end{cases}
```

The map is additive, $`M_r(A+B)=M_r(A)+M_r(B)`$ for all matrices $`A,B`$, and homogeneous, $`M_r(cA)=cM_r(A)`$ for every $`c\in\mathbb C`$ and every matrix $`A`$. Both identities hold entrywise. It is continuous in the product topology, since each output coordinate is either the corresponding input projection or the constant zero function.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L63-L64)

```lean
/-- For a relation r on indices, the continuous complex-linear map on matrices keeping entry
(i,j) when r(i,j) holds and replacing it by zero otherwise. -/
@[simp] def entryMask r [DecidableRel r] := (⟨⟨(of fun i j ↦ if r i j then · i j
  else 0), by aesop⟩, by aesop⟩ : Matrix n n ℂ →ₗ[ℂ] _).toContinuousLinearMap
```
