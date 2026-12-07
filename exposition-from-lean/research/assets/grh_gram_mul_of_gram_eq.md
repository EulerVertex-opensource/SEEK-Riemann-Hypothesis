---
type: lemma
title: "Gram matrix identity for a product of invertible matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "gram_mul_of_gram_eq"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "181-182"
---

## Statement

Let $`R`$ be a commutative ring with involution (`StarRing`), $`n`$ a finite index type, $`J, J', J'' \in M_n(R)`$, and $`x, y \in \mathrm{GL}_n(R)`$. If $`x^* J x = J'`$ and $`y^* J' y = J''`$, then
```math
(xy)^* J (xy) = J''.
```

## Proof

By associativity of matrix multiplication and $`(xy)^* = y^* x^*`$ (`gram_mul`),
```math
(xy)^* J (xy) = y^* (x^* J x) y = y^* J' y = J''.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L181-L182)

```lean
lemma gram_mul_of_gram_eq {J J' J''} {x y : GL n R} (h : x.1ᴴ * J * x = J') (k : y.1ᴴ * J' * y =
  J'') : (x * y).1ᴴ * J * (x * y).1 = J'' := k ▸ h ▸ gram_mul ..
```
