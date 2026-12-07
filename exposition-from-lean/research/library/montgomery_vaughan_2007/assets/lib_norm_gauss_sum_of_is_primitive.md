---
type: theorem
title: "Absolute value of the Gauss sum of a primitive Dirichlet character"
status: draft
source:
  kind: textbook
  paper_id: montgomery_vaughan_2007
  location: "Theorem 9.7"
depends_on: []
uses_definitions: []
tags: [grh-lean, lean-standard-cited, gauss-sum]
formal:
  system: lean4
  decl: "norm_gaussSum_of_isPrimitive"
  module: "Lib.Analytic.PolyaVinogradov.PolyaVinogradov"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/PolyaVinogradov/PolyaVinogradov.lean"
  lines: "21-24"
  statement_hash: "835954cbca9e"
  proof_hash: "360027940651"
---

## Statement

Let $`q\ge 1`$ be an integer and let $`\chi`$ be a primitive Dirichlet character modulo $`q`$, viewed as a function $`\mathbb Z/q\mathbb Z\to\mathbb C`$ that vanishes off the units. Let $`\psi`$ be the standard additive character of $`\mathbb Z/q\mathbb Z`$, $`\psi(j \bmod q)=\exp(2\pi i j/q)`$, and let

```math
G(\chi)=\sum_{a\in \mathbb Z/q\mathbb Z} \chi(a)\,\psi(a).
```

Then

```math
|G(\chi)|=\sqrt q.
```

## Proof

This is Montgomery and Vaughan, *Multiplicative Number Theory I*, Theorem 9.7, for the additive character with positive exponent; the sum runs over one representative of each residue class. For $`q=1`$ the only character and the only residue class are trivial and $`G(\chi)=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/PolyaVinogradov/PolyaVinogradov.lean#L21-L24)

```lean
lemma norm_gaussSum_of_isPrimitive (hχ : χ.IsPrimitive) : ‖gaussSum χ stdAddChar‖ = √q := by
  simpa [funext hχ.fourierTransform_eq_inv_mul_gaussSum, dft_mul_const, dft_comp_neg,
    fourierTransform_eq_gaussSum_mulShift, ← AddChar.inv_mulShift, ← star_gaussSum_eq] using
    congr(√‖$(dft_dft χ) (-1)‖)
```
