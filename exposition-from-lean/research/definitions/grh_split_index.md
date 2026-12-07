---
type: definition
title: "Split index type"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitIndex"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "44-44"
  statement_hash: "efe1f40afeef"
  proof_hash: "69092e45a9f2"
---

## Statement

For each natural number $`\varrho`$ and each set $`\mu`$, we write $`\mathrm{Fin}\,\varrho\oplus\mu\oplus\mathrm{Fin}\,\varrho`$ for the split index set, defined by

```math
\mathrm{Fin}\,\varrho\oplus\mu\oplus\mathrm{Fin}\,\varrho
:= \mathrm{Fin}\,\varrho \sqcup \bigl(\mu \sqcup \mathrm{Fin}\,\varrho\bigr),
\qquad \mathrm{Fin}\,\varrho=\{i\in\mathbb N:i<\varrho\}.
```

Here $`\sqcup`$ denotes the tagged disjoint union, with $`\iota_1`$ and $`\iota_2`$ the inclusions of its left and right summands. A first-block index $`i`$ is tagged $`\iota_1(i)`$, a middle index $`m\in\mu`$ is tagged $`\iota_2(\iota_1(m))`$, and a last-block index $`j`$ is tagged $`\iota_2(\iota_2(j))`$. Both outer blocks are empty when $`\varrho=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L44-L44)

```lean
/-- The index set made of ϱ indices, a middle set μ, and ϱ further indices, as a disjoint union. -/
abbrev SplitIndex ϱ (μ : Type) := Fin ϱ ⊕ μ ⊕ Fin ϱ
```
