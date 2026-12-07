---
type: definition
title: "Level of an index in the split index set"
status: draft
depends_on: [grh_split_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "FI.level"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "77-77"
  statement_hash: "0624f20592b6"
  proof_hash: "f6b2c141db4f"
---

## Statement

We write $`\mathrm{lev}`$ for the level function on the [split index set](grh_split_index.md) $`\mathrm{Fin}\,\varrho\oplus\mu\oplus\mathrm{Fin}\,\varrho`$. It assigns to each index a natural number: $`i`$ on the first block, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on the last block.

**Scope and conventions.** $`\varrho\in\mathbb{N}`$ and $`\mu`$ is a set. Here $`\mathrm{Fin}\,\varrho=\{0,\dots,\varrho-1\}`$, and $`\mathrm{Fin}\,\varrho\oplus\mu\oplus\mathrm{Fin}\,\varrho=\mathrm{Fin}\,\varrho\sqcup(\mu\sqcup\mathrm{Fin}\,\varrho)`$ is the disjoint union, nested to the right. An element of $`\mathrm{Fin}\,\varrho`$ is read as a natural number. Subtraction is truncated subtraction on $`\mathbb{N}`$.

**Definition.** The function $`\mathrm{lev}\colon\mathrm{Fin}\,\varrho\oplus\mu\oplus\mathrm{Fin}\,\varrho\to\mathbb{N}`$ is

```math
\mathrm{lev}(x)=\begin{cases}
i & \text{if } x \text{ is the index } i\in\mathrm{Fin}\,\varrho \text{ of the first block},\\
\varrho & \text{if } x \text{ is an index } m\in\mu \text{ of the middle block},\\
2\varrho-i & \text{if } x \text{ is the index } i\in\mathrm{Fin}\,\varrho \text{ of the last block}.
\end{cases}
```

In the last case $`i<\varrho`$, so the truncated subtraction is ordinary subtraction and the value lies in $`\{\varrho+1,\dots,2\varrho\}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L77-L77)

```lean
def FI.level {ϱ μ} : SplitIndex ϱ μ → ℕ := (↑) ⊕ᵥ ((fun _ ↦ ϱ) ⊕ᵥ (2 * ϱ - ·))
```
