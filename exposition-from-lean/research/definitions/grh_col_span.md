---
type: definition
title: "Column span of a matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "colSpan"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "26-26"
---

## Statement

Let $`R`$ be a commutative ring, let $`n`$ be any index type and $`k`$ a finite index type, and let $`X \in M_{n \times k}(R)`$. The column span of $`X`$ is the $`R`$-submodule of $`R^n`$ given by the range of the linear map $`v \mapsto X v`$ from $`R^k`$ to $`R^n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L26-L26)

```lean
abbrev colSpan [Fintype k] := X.mulVecLin.range
```
