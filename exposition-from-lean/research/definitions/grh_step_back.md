---
type: definition
title: "Moving a Letter Backward under Frobenius"
status: draft
depends_on: [grh_letter_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.Letter.stepBack"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "195-195"
  statement_hash: "7c7f5c768c4f"
  proof_hash: "1496925681ef"
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Write $`f`$ for the positive integer parameter of $`k`$. The letters of $`k`$ are the units of the subfield $`\mathbb F_{p^f}`$ of $`\mathcal O^\flat`$ consisting of the elements $`x`$ with $`x^{p^f}=x`$. Let $`F_k`$ be the [Frobenius permutation](grh_letter_frob.md) $`i\mapsto i^p`$ of these letters.

For a letter $`i`$ and a natural number $`a`$, we write $`i^{p^{-a}}\in\mathbb F_{p^f}^\times`$ for the letter $`a`$ steps back from $`i`$:

```math
i^{p^{-a}}=(F_k^a)^{-1}(i).
```

The power $`F_k^a`$ denotes $`a`$-fold composition, with $`F_k^0`$ the identity. Equivalently, apply the inverse Frobenius permutation $`a`$ times to $`i`$. In particular, for $`a=0`$ this is $`i`$ itself.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L195-L195)

```lean
/-- The letter a steps before i: the image of i under the a-th power of the inverse of the
permutation x ↦ x^p. -/
@[simp] abbrev Letter.stepBack := (k.letterFrob ^ a)⁻¹ i
```
