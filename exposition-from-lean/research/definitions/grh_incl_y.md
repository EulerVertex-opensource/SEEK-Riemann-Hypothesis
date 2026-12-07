---
type: definition
title: "Inclusion of the basis index set into the next grading"
status: draft
depends_on: [grh_data_y, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.inclY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "23-23"
  statement_hash: "ad164996b27b"
  proof_hash: "6b8d6e3669ae"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`j\in\mathbb N`$. Write $`I_j`$ for the [basis index set](grh_data_y.md) of $`Y_j`$, $`I_Y`$ for its initial block of [row indices](grh_row_index.md), and $`t=5r`$, where $`r`$ is the row rank of $`D`$. The index sets are defined recursively by $`I_0=I_Y`$ and $`I_{k+1}=I_k\sqcup\{0,\ldots,t-1\}`$ for every $`k\in\mathbb N`$. We write $`I_j\hookrightarrow I_{j+1}`$ for the embedding that sends each $`y\in I_j`$ to its copy in the left summand of $`I_{j+1}=I_j\sqcup\{0,\ldots,t-1\}`$. It is injective because the left inclusion of a disjoint union is injective.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L23-L23)

```lean
/-- The inclusion of the basis index set of Y_j in that of Y_{j+1} as the first summand. -/
abbrev Data.inclY (j : ℕ) : D.Y j ↪ D.Y (j + 1) := .inl
```
