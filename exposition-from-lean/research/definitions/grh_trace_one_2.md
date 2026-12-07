---
type: definition
title: "Choice of a trace-one element"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "TraceOne"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "11-11"
  statement_hash: "c9eaaf3e23e1"
  proof_hash: "c9eaaf3e23e1"
---

## Statement

For a commutative ring $`A`$ with a star-ring structure, a trace-one element of $`A`$ is a chosen element whose sum with its star is the multiplicative identity.

Precisely, writing $`x\mapsto x^*`$ for the given star operation on $`A`$, the datum and required condition are
```math
\tau\in A,\qquad \tau+\tau^*=1_A.
```
The element $`\tau`$ is the chosen element, and it is required that this equality hold. Here the star is the given ring operation, not necessarily complex conjugation; no uniqueness of $`\tau`$ is required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L11-L11)

```lean
class TraceOne A [CommRing A] [StarRing A] where (τ : A) (tau_add_star : τ + star τ = 1)
```
