---
type: definition
title: "Conjugation of a Power-of-Two Diagonal Matrix by an Invertible Complex Matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "twoPowDiagConj"
  module: "Lib.DiscreteSeries.Character.SectorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/SectorBound.lean"
  lines: "137-137"
  statement_hash: "cf576ce512c2"
  proof_hash: "de9045490183"
---

## Statement

Let $`n`$ be a finite index set, let $`u\in\mathrm{GL}_n(\mathbb C)`$, and let $`f\colon n\to\mathbb Z`$. Identify $`u`$ with its underlying complex matrix, and write $`u^*`$ for its conjugate transpose. We write $`u^*\mathrm{diag}(2^{f})u`$ for the complex matrix with rows and columns indexed by $`n`$ given by

```math
u^*\mathrm{diag}(2^{f})u=u^*\mathrm{diag}\bigl((2^{f(i)})_{i\in n}\bigr)u.
```

The diagonal factor has entry $`2^{f(i)}`$ at $`(i,i)`$ and zero off the diagonal. Powers are taken in $`\mathbb C`$ with integer exponents, so $`2^0=1`$ and $`2^{-k}=1/2^k`$ for positive integers $`k`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/SectorBound.lean#L137-L137)

```lean
/-- The matrix u*·diag(2^{f_i})·u, for u in GL_n(ℂ) and an integer vector f. -/
@[simp] noncomputable abbrev twoPowDiagConj := u.1ᴴ * diagonal ((2 : ℂ) ^ f ·) * u
```
