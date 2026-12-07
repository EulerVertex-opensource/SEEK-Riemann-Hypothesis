---
type: definition
title: "Double coset space of two subgroups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "DoubleCosets"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "109-109"
---

## Statement

Let $`G`$ be a group and let $`\Gamma, K' \le G`$ be subgroups. The double coset space $`\mathrm{DoubleCosets}(\Gamma, K')`$ is the quotient $`\Gamma \backslash G / K'`$ of $`G`$ by the left action of $`\Gamma`$ and the right action of $`K'`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L109-L109)

```lean
abbrev DoubleCosets := @Quotient G _ Γ K'
```
