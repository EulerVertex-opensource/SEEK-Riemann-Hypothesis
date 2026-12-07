---
type: definition
title: "Entrywise embedding of a matrix into the finite adeles"
status: draft
source:
  kind: note
  location: "Appendix A, item A.609 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "Filling.finAdeleMat"
  module: "New.Filling.GramLiouville"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GramLiouville.lean"
  lines: "18-18"
---

## Statement

For a number field $`E`$, arbitrary index types $`m,n`$, and a matrix $`M:m\times n\to E`$, define its finite-adele matrix $`\widetilde M`$ by applying the canonical embedding $`E\to\mathbb A_f(E)`$ to each entry:

```math
\widetilde M:m\times n\to\mathbb A_f(E),\qquad
\bigl(\widetilde M\bigr)_{ij}=\iota(M_{ij})\quad(i\in m,\ j\in n),
```

where $`\mathbb A_f(E)=\mathbb A_f(\mathcal O_E,E)`$, $`\mathcal O_E`$ is the ring of integers of $`E`$, and $`\iota`$ is the canonical coercion into this ring. Neither index type is required to be finite, and no CM-field hypothesis is imposed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GramLiouville.lean#L18-L18)

```lean
noncomputable abbrev finAdeleMat := M.map ((↑) : E → 𝔸f E)
```
