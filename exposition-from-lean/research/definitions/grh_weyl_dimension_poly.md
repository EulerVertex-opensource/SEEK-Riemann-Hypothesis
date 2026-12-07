---
type: definition
title: "Weyl Dimension Polynomial"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylDimensionPoly"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "48-49"
  statement_hash: "449a6b02c215"
  proof_hash: "b9c6076260e0"
---

## Statement

Let $`I`$ be a finite set and let $`l:I\to\mathbb Z`$. Set $`N=|I|`$ and view the values of $`l`$ as real numbers in the following formula. The real-valued Weyl dimension polynomial of $`l`$ is the real number

```math
\frac{\displaystyle\prod_{i\in I}\ \prod_{\substack{j\in I\\l(j)< l(i)}}\frac{l(i)-l(j)}{2}}{\displaystyle\prod_{k=0}^{N-1}k!}.
```

The numerator includes exactly the ordered pairs $`(i,j)`$ for which $`l(j)< l(i)`$, so pairs with equal values contribute no factor. The denominator is the product of $`k!`$ over the natural numbers $`k< N`$. Empty products equal $`1`$, so the value is $`1`$ when $`I`$ is empty.

## Relation to the standard definition

Suppose the values of $`l`$ are pairwise distinct and of the same parity, order $`I`$ as $`i_1,\dots,i_N`$ with $`l(i_1)>\dots>l(i_N)`$, and set $`m_r=\tfrac12\bigl(l(i_r)-l(i_N)\bigr)+r-N`$. Then $`m_1\ge\dots\ge m_N`$ are integers with $`m_r-m_s+s-r=\tfrac12\bigl(l(i_r)-l(i_s)\bigr)`$, and since $`\prod_{k=0}^{N-1}k!=\prod_{1\le r< s\le N}(s-r)`$, the value is the dimension $`\prod_{r< s}(m_r-m_s+s-r)/(s-r)`$ of the irreducible representation of $`\mathrm U(N)`$ with highest weight $`m`$ given by the [Weyl dimension formula](../library/knapp_lie_groups_beyond/assets/lib_weyl_dimension_formula.md). When two values of $`l`$ coincide, the standard formula gives $`0`$, while the product here omits those pairs; this is a convention of the project.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L48-L49)

```lean
/-- For l = 2λ, the product of λ_i − λ_j over all pairs of indices with λ_j < λ_i, divided by
∏_{i<n} i!. -/
def weylDimensionPoly := (∏ i, ∏ j with l j < l i, (l i - l j : ℝ) / 2) / ∏ i ∈ range (card n),
  ↑i.factorial
```
