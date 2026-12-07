---
type: lemma
title: "Block-diagonal projection by averaging over a sign matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "blockDiagPart_eq"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "137-138"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon : n \to \mathbb{Z}^\times`$ be a sign tuple with diagonal sign matrix $`J_\varepsilon = \mathrm{diag}(\varepsilon)`$, and let $`x \in M_n(\mathbb{C})`$. Let $`\mathrm{blockDiagPart}_\varepsilon(x)`$ be the matrix obtained from $`x`$ by keeping entry $`(i, j)`$ when $`\varepsilon_i = \varepsilon_j`$ and setting it to $`0`$ otherwise. Then

```math
\mathrm{blockDiagPart}_\varepsilon(x) = \frac{1}{2}\bigl(x + J_\varepsilon x J_\varepsilon\bigr).
```

## Proof

Comparing $`(i, j)`$-entries, the right-hand side equals $`\frac{1}{2}(1 + \varepsilon_i \varepsilon_j) x_{i,j}`$. Since $`\varepsilon_i, \varepsilon_j \in \{\pm 1\}`$, we have $`\varepsilon_i \varepsilon_j = 1`$ when $`\varepsilon_i = \varepsilon_j`$ and $`\varepsilon_i \varepsilon_j = -1`$ otherwise, which gives $`x_{i,j}`$ in the former case and $`0`$ in the latter.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L137-L138)

```lean
lemma blockDiagPart_eq x : blockDiagPart ε x = (2⁻¹ : ℂ) • (x + signMatrix ε * x * signMatrix
  ε) := by ext; simp [blockDiagPart, signMatrix, field]; norm_cast; split <;> simp_all
```
