---
type: definition
title: "Weights indexed by infinite places"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Weight"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "120-120"
  statement_hash: "b3f6978784d9"
  proof_hash: "c6599b60bd30"
---

## Statement

Let $`E`$ be a field, and write $`V_E^\infty`$ for its set of infinite places. We write $`\mathrm{Wt}(E)`$ for the set of weights of $`E`$, defined by

```math
\mathrm{Wt}(E)=\bigl(V_E^\infty\to(\mathbb N\to\mathbb N)\bigr)\times\bigl(V_E^\infty\to\mathbb Z\bigr).
```

A weight is a pair $`(c,d)`$. For each $`w\in V_E^\infty`$ and each $`h\in\mathbb N=\{0,1,2,\ldots\}`$, the value $`c(w)(h)`$ is interpreted as the number of columns of height $`h`$ in a Young diagram at $`w`$. The value $`d(w)`$ is the integer exponent of the determinant at $`w`$. Both functions are arbitrary, including the value of the column count at height zero. The definition imposes no finite-support condition on the column counts.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L120-L120)

```lean
/-- Weights: at each infinite place of E, the number of columns of each height of a Young
diagram, and an integer exponent of the determinant. -/
abbrev Weight (E : Type) [Field E] := (InfinitePlace E → ℕ → ℕ) × (InfinitePlace E → ℤ)
```
