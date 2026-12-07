---
type: definition
title: "The subfield ℚ(i√d) of ℂ attached to a natural number d"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "QuadField"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "52-52"
  statement_hash: "e26e791e1209"
  proof_hash: "dc5a19822c7d"
---

## Statement

For each natural number $`d \in \mathbb{N}`$, let $`K_d`$ be the subfield of $`\mathbb{C}`$ generated over $`\mathbb{Q}`$ by the single number $`i\sqrt{d}`$.

```math
K_d := \mathbb{Q}\left(i\sqrt{d}\right) \subseteq \mathbb{C}.
```

Here $`\sqrt{d}`$ is the nonnegative real square root of $`d`$. We view it in $`\mathbb{C}`$ through the standard inclusion $`\mathbb{R}\hookrightarrow\mathbb{C}`$. The number $`i`$ is the imaginary unit. The set $`K_d`$ is the smallest subfield of $`\mathbb{C}`$ containing $`\mathbb{Q}`$ and $`i\sqrt{d}`$. It is an intermediate field of $`\mathbb{C}`$ over $`\mathbb{Q}`$, where $`\mathbb{C}`$ is a $`\mathbb{Q}`$-algebra via the standard structure induced by the inclusion of the rationals.

Since $`(i\sqrt{d})^2=-d`$, for $`d\ge 1`$ this field is $`\mathbb{Q}(\sqrt{-d})`$. For $`d=0`$ it is $`\mathbb{Q}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L52-L52)

```lean
def QuadField := ℚ⟮I * √d⟯
```
