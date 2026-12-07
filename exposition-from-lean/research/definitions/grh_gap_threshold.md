---
type: definition
title: "Gap threshold of a finite type and a natural number"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "gapThreshold"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "36-36"
  statement_hash: "ee861420cddc"
  proof_hash: "3a692a755352"
---

## Statement

The gap threshold of a finite set $`n`$ and a natural number $`A`$ is the real number $`500\,|n|^3 + A`$.

**Definition.** Let $`n`$ be a finite set, and let $`A \in \mathbb{N}`$. Write $`|n| \in \mathbb{N}`$ for the cardinality of $`n`$. The gap threshold of $`n`$ and $`A`$ is the real number

```math
500\cdot |n|^{3} + A \;\in\; \mathbb{R}.
```

**Conventions.** The value is a real number. The expression is read as $`(500\cdot(|n|^3)) + A`$, with $`|n|`$ and $`A`$ viewed as real numbers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L36-L36)

```lean
abbrev gapThreshold n [Fintype n] (A : ℕ) : ℝ := 500 * card n ^ 3 + A
```
