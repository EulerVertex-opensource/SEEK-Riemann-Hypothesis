---
type: lemma
title: "Annihilation of a principal ideal quotient by a natural power"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_quot_span]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "nsmul_quot_eq_zero"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "81-82"
---

## Statement

Let $`O`$ be a commutative ring, $`a \in O`$, and $`\ell, M \in \mathbb{N}`$ such that $`a \mid \ell^M`$ in $`O`$. Then $`\ell^M \cdot x = 0`$ for every element $`x`$ in the [quotient ring](../definitions/grh_quot_span.md) $`\mathrm{QuotSpan}(a) = O / (a)`$.

## Proof

Since $`a \mid \ell^M`$ in $`O`$, multiplication by $`\ell^M`$ in $`O / (a)`$ annihilates every element, which coincides with the $`\mathbb{N}`$-scalar multiplication $`\ell^M \cdot x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L81-L82)

```lean
lemma nsmul_quot_eq_zero {ℓ M : ℕ} (h : a ∣ ℓ ^ M := by rfl) : ∀ x : QuotSpan a, ℓ ^ M • x = 0 :=
  mod_cast smul_quot_eq_zero_of_dvd h
```
