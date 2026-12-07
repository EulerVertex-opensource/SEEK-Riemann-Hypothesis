---
type: lemma
title: "Entry masking does not increase the Frobenius norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_entry_mask]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "norm_entryMask_le"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "82-83"
---

## Statement

Let $`n`$ be a finite index set, let $`r`$ be a decidable binary relation on $`n`$, and let $`X \in M_n(\mathbb{C})`$ equipped with the Frobenius norm. Then the [entry-masked matrix](../definitions/grh_entry_mask.md) $`\mathrm{entryMask}_r(X)`$ satisfies

```math
\|\mathrm{entryMask}_r(X)\| \le \|X\|.
```

## Proof

By definition of the Frobenius norm, $`\|Y\| = \bigl(\sum_{i,j} |Y_{i,j}|^2\bigr)^{1/2}`$. For every $`(i, j)`$, the entry of $`\mathrm{entryMask}_r(X)`$ is either $`X_{i,j}`$ or $`0`$, so $`|\mathrm{entryMask}_r(X)_{i,j}| \le |X_{i,j}|`$, and monotonicity of the sum and square root yields the inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L82-L83)

```lean
lemma norm_entryMask_le {r} [DecidableRel r] : ‖entryMask r
  X‖ ≤ ‖X‖ := by simp [frobenius_norm_def]; gcongr; bound
```
