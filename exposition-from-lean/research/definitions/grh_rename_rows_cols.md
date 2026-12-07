---
type: definition
title: "Renaming Row and Column Indices in a Polynomial Ring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "renameRowsCols"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "49-50"
---

## Statement

Let $`\iota, a, b, c, d`$ be index types, and let $`e : a \to c`$ and $`f : b \to d`$ be maps of row and column indices. The $`\mathbb{C}`$-algebra homomorphism

```math
\mathrm{renameRowsCols}(e, f) : \mathbb{C}[X_{i, r, s}]_{(i, r, s) \in \iota \times (a \times b)} \to \mathbb{C}[X_{i, r', s'}]_{(i, r', s') \in \iota \times (c \times d)}
```

is the variable-renaming map sending each indeterminate $`X_{(i, (r, s))}`$ to $`X_{(i, (e(r), f(s)))}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L49-L50)

```lean
abbrev renameRowsCols {ι a b c d} (e : a → c) (f : b → d) :=
  rename (R := ℂ) (Prod.map (@id ι) (Prod.map e f))
```
