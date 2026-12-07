---
type: definition
title: "Kronecker product of a finite family of matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "kroneckerPi"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "27-27"
---

## Statement

Let $`R`$ be a commutative ring, let $`S`$ be a finite index set, and for each $`s \in S`$ let $`a_s, b_s`$ be index types and $`A_s \in M_{a_s \times b_s}(R)`$. The Kronecker product $`\mathrm{kroneckerPi}(A)`$ of the family $`(A_s)_{s \in S}`$ is the matrix over $`R`$ indexed by $`(\prod_{s \in S} a_s) \times (\prod_{s \in S} b_s)`$ whose $`(\beta, \alpha)`$-entry is

```math
\bigl(\mathrm{kroneckerPi}(A)\bigr)_{\beta, \alpha} = \prod_{s \in S} (A_s)_{\beta(s), \alpha(s)}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L27-L27)

```lean
def kroneckerPi := of fun β α : ∀ _, _ ↦ ∏ s, A s (β s) (α s)
```
