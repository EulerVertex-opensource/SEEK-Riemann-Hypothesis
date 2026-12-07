---
type: definition
title: "Type of elements of a submodule"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SubmoduleElem"
  module: "Lib.General.LinearAlgebra.Base"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/Base.lean"
  lines: "57-57"
  statement_hash: "e4a25332c086"
  proof_hash: "f1c58ca9dacf"
---

## Statement

Let $`A`$ be a semiring, let $`M`$ be an additive commutative monoid with an $`A`$-module structure, and let $`S`$ be an $`A`$-submodule of $`M`$. The elements of $`S`$ form the set

```math
\{x \in M \mid x \in S\},
```

which we denote again by $`S`$, writing $`x\in S`$. An element consists of an underlying element $`x`$ of $`M`$ together with the fact that $`x`$ belongs to $`S`$. The inclusion into $`M`$ returns the underlying element $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/Base.lean#L57-L57)

```lean
/-- The type of elements of a submodule S of a module M over a semiring A. -/
abbrev SubmoduleElem (S : Submodule A M) := ↥S
```
