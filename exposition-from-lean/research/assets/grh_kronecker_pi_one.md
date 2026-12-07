---
type: lemma
title: "Kronecker product of identity matrices is the identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_kronecker_pi]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "kroneckerPi_one"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "32-33"
---

## Statement

Let $`R`$ be a commutative ring, let $`S`$ be a finite index set, and for each $`s \in S`$ let $`a_s`$ be an index type. Then the [Kronecker product](../definitions/grh_kronecker_pi.md) of the family of identity matrices $`I_{a_s} \in M_{a_s}(R)`$ is the identity matrix on $`\prod_{s \in S} a_s`$.

## Proof

For any $`\beta, \alpha \in \prod_{s \in S} a_s`$, the $`(\beta, \alpha)`$-entry of $`\mathrm{kroneckerPi}(s \mapsto 1)`$ is $`\prod_{s \in S} \delta_{\beta(s), \alpha(s)}`$, which equals $`1`$ if $`\beta(s) = \alpha(s)`$ for all $`s \in S`$ (that is, $`\beta = \alpha`$) and $`0`$ otherwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L32-L33)

```lean
@[simp] lemma kroneckerPi_one : @kroneckerPi R _ S _ a a (fun _ ↦ 1) = 1 :=
  Matrix.ext (by simp [kroneckerPi, prod_boole, funext_iff])
```
