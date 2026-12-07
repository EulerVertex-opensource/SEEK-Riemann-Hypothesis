---
type: lemma
title: "Closure of the sign-matrix centralizer under inversion"
status: draft
source:
  kind: note
depends_on: [grh_mem_block_diag_alg_iff_commute]
uses_definitions: [grh_block_diag_alg]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "blockDiagAlg.inv_mem"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "184-185"
---

## Statement

Let $`n`$ be a finite index type, let $`\varepsilon : n \to \mathbb{Z}^\times`$ be a sign assignment, and let $`x \in M_n(\mathbb{C})`$ belong to the [block-diagonal subalgebra](../definitions/grh_block_diag_alg.md) $`\mathrm{blockDiagAlg}(\varepsilon)`$. Then $`x^{-1}`$ also belongs to $`\mathrm{blockDiagAlg}(\varepsilon)`$, where $`x^{-1}`$ is the usual matrix inverse when $`x`$ is invertible and the zero matrix when $`x`$ is singular.

## Proof

By [membership in the block-diagonal algebra](../assets/grh_mem_block_diag_alg_iff_commute.md), $`x`$ commutes with $`J_\varepsilon = \mathrm{diag}(\varepsilon)`$, i.e., $`J_\varepsilon x = x J_\varepsilon`$. If $`x`$ is invertible, multiplying this identity on the left and right by $`x^{-1}`$ yields $`x^{-1} J_\varepsilon = J_\varepsilon x^{-1}`$. If $`x`$ is singular, then $`x^{-1} = 0`$ by convention, which trivially commutes with $`J_\varepsilon`$. In both cases $`x^{-1}`$ commutes with $`J_\varepsilon`$, so $`x^{-1} \in \mathrm{blockDiagAlg}(\varepsilon)`$ by the same centralizer criterion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L184-L185)

```lean
@[simp] lemma blockDiagAlg.inv_mem : x⁻¹ ∈ blockDiagAlg ε := by grind [mem_blockDiagAlg_iff_commute,
  x.zpow_neg_one, Matrix.Commute.zpow_right]
```
