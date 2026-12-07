---
type: lemma
title: "Membership in the maximal compact subgroup is equivalent to commuting with the sign matrix"
status: draft
source:
  kind: note
depends_on: [grh_mem_block_diag_alg_iff_commute]
uses_definitions: [grh_u_sign, grh_max_compact_u]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_maxCompactU"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "153-155"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon : n \to \mathbb{Z}^\times`$ be a sign tuple with diagonal sign matrix $`J_\varepsilon = \mathrm{diag}(\varepsilon)`$, and let $`g \in \mathrm{USign}(\varepsilon)`$ be an element of the [indefinite unitary group](../definitions/grh_u_sign.md). Then $`g`$ belongs to the [maximal compact subgroup](../definitions/grh_max_compact_u.md) $`K = \mathrm{maxCompactU}(\varepsilon)`$ if and only if its underlying matrix belongs to $`\mathrm{blockDiagAlg}(\varepsilon)`$ (equivalently, commutes with $`J_\varepsilon`$).

## Proof

By definition, $`g \in K`$ means $`g^* g = I`$, while $`g \in \mathrm{USign}(\varepsilon)`$ means $`g^* J_\varepsilon g = J_\varepsilon`$. Using $`J_\varepsilon^2 = I`$ and invertibility of $`g`$, the condition $`g^* g = I`$ is equivalent to $`g^* = g^{-1}`$, which under $`g^* J_\varepsilon g = J_\varepsilon`$ holds if and only if $`J_\varepsilon g = g J_\varepsilon`$, i.e., $`g \in \mathrm{blockDiagAlg}(\varepsilon)`$ by [membership in the block-diagonal algebra](../assets/grh_mem_block_diag_alg_iff_commute.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L153-L155)

```lean
lemma mem_maxCompactU {g} : g ∈ maxCompactU ε ↔ ↑g ∈ blockDiagAlg ε := mem_U.trans (by
  revert g; simp [mem_U, ↓mem_blockDiagAlg_iff_commute]; grind [signMatrix_mul_self,
    mul_eq_one_comm, commute_iff_eq])
```
