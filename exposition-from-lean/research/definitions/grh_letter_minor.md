---
type: definition
title: "Determinant of a selected submatrix of variables"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "letterMinor"
  module: "Lib.Adelic.Adeles.IdeleHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/IdeleHilbert90.lean"
  lines: "21-21"
---

## Statement

Let $`\Phi`$, $`l`$, $`n`$, $`n'`$ be index types with $`l`$ finite, and fix $`\tau \in \Phi`$ together with row indices $`i \colon l \to n'`$ and column indices $`j \colon l \to n`$. The minor $`\mathrm{letterMinor}(\tau, i, j)`$ is the polynomial in $`\mathbb{C}[\Phi \times n' \times n]`$ defined as the determinant of the $`l \times l`$ submatrix of indeterminates:

```math
\mathrm{letterMinor}(\tau, i, j) = \det\!\left(X_{\tau, i(a), j(b)}\right)_{a, b \in l}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/IdeleHilbert90.lean#L21-L21)

```lean
noncomputable def letterMinor := (Matrix.of fun a b ↦ @MvPolynomial.X ℂ _ _ (τ, i a, j b)).det
```
