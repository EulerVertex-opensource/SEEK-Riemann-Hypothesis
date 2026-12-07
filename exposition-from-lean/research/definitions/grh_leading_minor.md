---
type: definition
title: "Leading principal minor of a square matrix"
status: draft
source:
  kind: note
  location: "Appendix A, item A.59 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "leadingMinor"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "142-142"
---

## Statement

The leading principal minor $`D_l`$ of an $`i\times i`$ matrix $`Z`$ is the determinant of its upper-left $`l\times l`$ submatrix, where $`l`$ ranges over $`\{0,1,\dots,i\}`$.

**Definition.** Let $`R`$ be a commutative ring and $`i\in\mathbb{N}`$. Let $`Z\in M_{i}(R)`$, with rows and columns indexed by $`\{0,\dots,i-1\}`$. Let $`l\in\{0,\dots,i\}`$, so $`l`$ is a natural number with $`0\le l\le i`$. Put $`\iota_l:\{0,\dots,l-1\}\to\{0,\dots,i-1\}`$, $`\iota_l(a)=a`$, the order-preserving inclusion for $`l\le i`$. Then

```math
D_l=\det\big(Z_{\iota_l(a),\,\iota_l(b)}\big)_{a,b\in \{0,\dots,l-1\}}=\det\big(Z_{ab}\big)_{0\le a,b<l}\in R .
```

For $`l=0`$ the value is $`1`$, the determinant of the empty matrix. For $`l=i`$ the value is $`\det Z`$. The matrix size $`i`$ is determined by the input matrix, and $`Z`$ and $`l`$ are the inputs. The final ring annotation specifies where the determinant takes its values.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L142-L142)

```lean
def leadingMinor {i} Z l := ((submatrix Z (castLE (@is_le i l)) (castLE l.is_le)).det : R)
```
