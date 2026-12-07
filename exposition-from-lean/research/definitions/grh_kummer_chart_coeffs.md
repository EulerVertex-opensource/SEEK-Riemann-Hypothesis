---
type: definition
title: "Coefficient data for a Kummer chart"
status: draft
depends_on: [grh_kummer_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.Coeffs"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "175-176"
  statement_hash: "0f659853e046"
  proof_hash: "195c8aa32257"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$. Write $`f`$ for the positive integer of the underlying chart of $`k`$ and let $`\mathbb F_{p^f}^\times`$ be the set of letters of $`k`$, namely the multiplicative group of the field $`\mathbb F_{p^f}`$ with $`p^f`$ elements in the tilt. A coefficient datum $`(O,\zeta)`$ for $`k`$ consists of the following.

- A commutative ring $`O`$.
- A $`p`$-adic integer ring structure on $`O`$. It supplies a $`\mathbb Z_p`$-algebra structure on $`O`$ and requires that $`O`$ be an integral domain and a discrete valuation ring of characteristic zero, finite and free as a $`\mathbb Z_p`$-module, with finite quotients by all nonzero ideals.
- An element $`\zeta\in O`$ such that

```math
\zeta^{\#\mathbb F_{p^f}^\times}=1_O,\qquad \#\mathbb F_{p^f}^\times=p^f-1,
```

that is, $`\zeta\in\mu_{p^f-1}(O)`$ is a root of unity of degree the number of letters. The equation allows any root whose multiplicative order divides $`p^f-1`$, including $`\zeta=1_O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L175-L176)

```lean
/-- A coefficient ring for the Kummer chart k: the integer ring O of a finite extension of ℚ_p
(`PadicIntegerRing`) with an element ζ satisfying ζ^(p^f − 1) = 1. -/
structure Coeffs where (O) [commRing : CommRing O] [algebraZp : PadicIntegerRing O p]
                       (ζ : LetterRoot O)
```
