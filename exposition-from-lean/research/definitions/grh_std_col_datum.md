---
type: definition
title: "Standard column datum of a matrix"
status: draft
depends_on: [grh_semilocal_field, grh_is_valuation_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdColDatum"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "46-46"
  statement_hash: "9bcfd7f9ad7e"
  proof_hash: "a622756ad72c"
uses_definitions: []
---

## Statement

Let $`F`$ be a [semilocal field](grh_semilocal_field.md) with distinguished subring $`O\subseteq F`$. Thus $`F`$ is a commutative topological ring with a locally compact Polish topology, its Borel measurable structure, and an additive Haar measure $`\mathrm{vol}`$. The structure specifies a compact open subring $`O`$ of measure one such that $`O\subseteq F`$ is a [valuation pair](grh_is_valuation_pair.md), and a unit $`\varpi\in F^\times`$ whose underlying element belongs to $`O`$ and is topologically nilpotent.

Let $`b`$ and $`n`$ be finite index sets, let $`\chi`$ be a multiplicative character of $`F`$ with values in $`\mathbb C`$, and let $`s\in\mathrm{Mat}_{b\times n}(F)`$. We write $`\phi^{\mathrm{col}}_{\chi,s}\colon\mathrm{Mat}_{n\times b}(F)\to\mathbb C`$ for the standard column datum, defined as follows. For each $`y\in\mathrm{Mat}_{n\times b}(F)`$, put $`d=\det(sy)`$, the determinant over $`F`$ of the $`b\times b`$ product with entries $`(sy)_{ij}=\sum_{k\in n}s_{ik}y_{kj}`$. Then

```math
\phi^{\mathrm{col}}_{\chi,s}(y)=
\begin{cases}
\chi(d)^{-1}, & \text{if } y_{ki}\in O\text{ for every }k\in n,\ i\in b,\text{ and }d\in O\text{ with }ud=1\text{ for some }u\in O,\\
0, & \text{otherwise}.
\end{cases}
```

The inverse in the first branch is the complex reciprocal. The condition on $`d`$ says that it is a unit of $`O`$. Empty index sets are allowed, with empty sums equal to $`0`$ and the determinant of the empty square matrix equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L46-L46)

```lean
/-- The standard datum of s: y ↦ χ⁻¹(det sy) if y is integral and det sy is a unit of O, and 0
otherwise. -/
def stdColDatum (y : Matrix n b F) := ite (IsIntMatrix O y) (invOnUnits χ (s * y).det) 0
```
