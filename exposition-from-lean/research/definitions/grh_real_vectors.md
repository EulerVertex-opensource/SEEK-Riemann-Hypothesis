---
type: definition
title: "Complex coordinates indexed by infinite places"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealVectors"
  module: "Lib.Shimura.Uniformisation.ModuliPoint"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/ModuliPoint.lean"
  lines: "45-45"
  statement_hash: "a3fa384ade1d"
  proof_hash: "4c67e2c170f7"
---

## Statement

Let $`E`$ be a field and let $`n`$ be an arbitrary index set. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. We write $`(\mathbb C^{V_E^\infty})^n`$ for the set of all maps

```math
n \to \bigl(V_E^\infty\to\mathbb C\bigr).
```

Thus an element assigns a complex number $`v(i)(w)`$ to each index $`i\in n`$ and each infinite place $`w\in V_E^\infty`$. Every coordinate is complex, including those indexed by real places. The definition imposes no further conditions on the coordinates and requires only that $`E`$ be a field.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/ModuliPoint.lean#L45-L45)

```lean
/-- The space (E ⊗ ℝ)ⁿ, written as n-tuples of elements of the product of copies of ℂ over the
infinite places of E. -/
abbrev RealVectors E (n : Type) [Field.{0} E] := n → InfinitePlace E → ℂ
```
