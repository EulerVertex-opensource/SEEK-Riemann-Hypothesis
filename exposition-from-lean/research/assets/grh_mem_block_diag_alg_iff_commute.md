---
type: lemma
title: "Membership in the block-diagonal algebra is equivalent to commuting with the sign matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_blockDiagAlg_iff_commute"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "132-132"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon : n \to \mathbb{Z}^\times`$ be a sign tuple with diagonal sign matrix $`J_\varepsilon = \mathrm{diag}(\varepsilon) \in M_n(\mathbb{C})`$, and let $`x \in M_n(\mathbb{C})`$. Then $`x`$ belongs to the block-diagonal subalgebra $`\mathrm{blockDiagAlg}(\varepsilon)`$ (defined as the centralizer of $`\{J_\varepsilon\}`$ in $`M_n(\mathbb{C})`$) if and only if $`J_\varepsilon x = x J_\varepsilon`$.

## Proof

Since $`\mathrm{blockDiagAlg}(\varepsilon)`$ is defined as the centralizer of the singleton $`\{J_\varepsilon\}`$, membership in it is tautologically equivalent to commuting with $`J_\varepsilon`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L132-L132)

```lean
lemma mem_blockDiagAlg_iff_commute : x ∈ blockDiagAlg ε ↔ Commute (signMatrix ε) x := forall_eq
```
