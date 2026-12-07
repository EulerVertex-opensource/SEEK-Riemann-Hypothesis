---
type: definition
title: "Difference of floors for a rational class and its additive inverse"
status: draft
depends_on: [grh_frac_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorDiff"
  module: "Lib.Cyclotomic.Stickelberger.GaussSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Stickelberger/GaussSums.lean"
  lines: "27-27"
  statement_hash: "332487a20c84"
  proof_hash: "04a9c43d303c"
---

## Statement

For each $`c\in\mathbb N`$ (including $`0`$) and $`x\in\mathbb Q/\mathbb Z`$, let $`\{x\}`$ denote the [unique rational representative](grh_frac_rep.md) of $`x`$ in $`[0,1)`$. The difference of floors of $`c`$ and $`x`$ is the integer

```math
\big\lfloor c\,\{x\}\big\rfloor-\big\lfloor c\,\{-x\}\big\rfloor.
```

Here $`-x`$ is the additive inverse in $`\mathbb Q/\mathbb Z`$, $`c`$ is viewed as a rational number in each product, and the subtraction is in $`\mathbb Z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Stickelberger/GaussSums.lean#L27-L27)

```lean
/-- For c in ℕ and x in ℚ/ℤ, the integer ⌊c⟨x⟩⌋ − ⌊c⟨−x⟩⌋, where ⟨·⟩ is the representative in
[0,1). -/
noncomputable def floorDiff x := ⌊c * QZ.fracRep x⌋ - ⌊c * (-x).fracRep⌋
```
