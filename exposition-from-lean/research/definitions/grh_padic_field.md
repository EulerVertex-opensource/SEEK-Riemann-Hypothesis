---
type: definition
title: "Normed fields equipped with a normed algebra structure over the p-adic rationals"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PadicField"
  module: "Lib.General.Algebra.AdicRingHomExt"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/AdicRingHomExt.lean"
  lines: "79-79"
  statement_hash: "0ce5b0d44136"
  proof_hash: "0ce5b0d44136"
---

## Statement

Let $`F`$ be a normed field and let $`p\in\mathbb N`$ be prime. We say that $`F`$ is a normed field over $`\mathbb Q_p`$ when it is equipped with a single datum: a normed algebra structure over the field $`\mathbb Q_p`$ of $`p`$-adic rationals, using the given normed-field structure on $`F`$. The field $`F`$ may be incomplete.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/AdicRingHomExt.lean#L79-L79)

```lean
/-- A normed field F that is a normed algebra over Q_p, not necessarily complete; the prime p is
read off from F. -/
class PadicField F (p : outParam ℕ) [Fact p.Prime] [NormedField F] extends NormedAlgebra ℚ_[p] F
```
