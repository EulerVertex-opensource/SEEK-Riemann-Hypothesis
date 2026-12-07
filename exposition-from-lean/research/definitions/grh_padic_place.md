---
type: definition
title: "A p-adic place of the complex numbers"
status: draft
source:
  kind: note
  location: "Appendix A, item A.30 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "PadicPlace"
  module: "Lib.General.Algebra.AdicRingHomExt"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/AdicRingHomExt.lean"
  lines: "87-89"
---

## Statement

Let $`p\in\mathbb N`$ be prime. Let $`\mathbb C_p`$ be the completion of a fixed algebraic closure of $`\mathbb Q_p`$ with respect to the $`p`$-adic norm. A $`p`$-adic place of $`\mathbb C`$ is a choice of a unital ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$. The map $`\iota_p`$ is the sole datum and preserves addition, multiplication, zero, and one. The place is indexed by $`p`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/AdicRingHomExt.lean#L87-L89)

```lean
class PadicPlace (p : outParam ℕ) [Fact p.Prime] where ιₚ : ℂ →+* ℂ_[p]

export PadicPlace (ιₚ)
```
