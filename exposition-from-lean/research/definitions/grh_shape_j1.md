---
type: definition
title: "Complex Gram matrix of the full split space"
status: draft
depends_on: [grh_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.J₁"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "29-29"
  statement_hash: "14acc254f10c"
  proof_hash: "2c9b811907c4"
---

## Statement

Let $`\mathfrak{s}`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`F=\{0,\ldots,\varrho-1\}`$, with $`F=\varnothing`$ when $`\varrho=0`$. We write $`J_{T_1}`$ for the complex matrix whose rows and columns are indexed by $`F\sqcup((\kappa\sqcup\{z\})\sqcup F)`$, where $`\{z\}`$ denotes the singleton indexing the extra middle basis vector. In block order given by the first copy of $`F`$, then $`\kappa`$, then $`\{z\}`$, then the last copy of $`F`$, its defining formula is

```math
J_{T_1}=
\begin{pmatrix}
0 & 0 & 0 & I_F\\
0 & I_\kappa & 0 & 0\\
0 & 0 & -1 & 0\\
I_F & 0 & 0 & 0
\end{pmatrix}.
```

Here $`I_F`$ pairs equal indices in the two copies of $`F`$, $`I_\kappa`$ is the identity on the coordinates of $`X_0`$, and $`-1`$ is the single entry at $`(z,z)`$. Thus the middle block is the [middle Gram matrix](grh_middle_gram.md) $`T_N=\mathrm{diag}(I_\kappa,-N)`$ at $`N=1`$. All displayed zero blocks have the dimensions of their row and column index sets. The entries are independent of the distinguished index $`k_0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L29-L29)

```lean
/-- The complex Gram matrix J₁ of the whole space in the standard basis: ϱ hyperbolic planes, 1
on X₀ and −1 at z; G₁ is its unitary group. -/
abbrev Shape.J₁ := (𝔰.middleGram (1 : ℂ)).splitGram
```
