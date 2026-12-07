---
type: definition
title: "Dyadic Diagonal Adelic Matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dyadicDiag"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "135-136"
  statement_hash: "0ef9583c551b"
  proof_hash: "be0e01c93d34"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be a finite index set, and let $`x\colon n\to\mathbb Z`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. The coefficient ring in this definition is

```math
\mathbb A_E=\left(\prod_{v\in V_E^\infty}\mathbb C\right)\times\mathbb A_{E,f},
```

where $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$ formed using its ring of integers. Let $`2_\infty=((2)_{v\in V_E^\infty},1)`$ be the unit of $`\mathbb A_E`$ equal to two at every infinite place. We write $`\mathrm{diag}(2_\infty^{x})`$ for the element of $`\mathrm{GL}_n(\mathbb A_E)`$, the diagonal matrix of the units $`2_\infty^{x_i}`$, whose underlying matrix has entries

```math
\mathrm{diag}(2_\infty^{x})_{ij}=\begin{cases}
 2_\infty^{x_i}=\bigl((2^{x_i})_{v\in V_E^\infty},1\bigr),& i=j,\\
 0,& i\ne j.
\end{cases}
```

The powers are integer powers of a unit. At exponent zero the entry is the identity, and negative exponents use reciprocals. The inverse matrix is diagonal with entries $`2_\infty^{-x_i}`$ and zero off the diagonal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L135-L136)

```lean
/-- For an integer vector x, the diagonal adelic matrix whose i-th entry is 2^{x_i} at the
infinite places and 1 at the finite places. -/
noncomputable def dyadicDiag {E : Type _} [Field E] [NumberField E] {n : Type _} [Fintype n]
    (x : n → ℤ) := diagGL (twoAtInfinity E ^ x ·)
```
