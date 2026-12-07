---
type: definition
title: "Polynomial labels of prescribed degree"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsLabel"
  module: "Lib.LocalGL.Green.FrobeniusOrbits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/FrobeniusOrbits.lean"
  lines: "48-48"
---

## Statement

Let $`k`$ be a field, let $`r \in \mathbb{N}`$, and let $`c \in k[X]`$ be a polynomial. We say that $`c`$ is a *label of degree $`r`$&#8203;* ($`\mathrm{IsLabel}(r, c)`$) if $`c`$ is monic, squarefree, has degree $`\mathrm{natDegree}(c) = r`$, and has nonzero constant term $`c(0) \ne 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/FrobeniusOrbits.lean#L48-L48)

```lean
def IsLabel := c.Monic ∧ Squarefree c ∧ c.natDegree = r ∧ c.coeff 0 ≠ 0
```
