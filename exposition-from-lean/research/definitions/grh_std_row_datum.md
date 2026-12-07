---
type: definition
title: "Standard row datum"
status: draft
depends_on: [grh_std_col_datum, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdRowDatum"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "50-50"
  statement_hash: "334393f09a7e"
  proof_hash: "2e1f230ae19b"
uses_definitions: []
---

## Statement

Let $`F`$ be a [semilocal field](grh_semilocal_field.md) with distinguished subring $`O\subseteq F`$. Let $`a,b,n`$ be index sets with $`n`$ finite, let $`e:b\sqcup a\xrightarrow{\sim}n`$ be a bijection, let $`\chi:F\to\mathbb C`$ be a multiplicative character, and fix a matrix $`s`$ over $`F`$ with rows indexed by $`b`$ and columns indexed by $`n`$.

For a matrix $`x`$ over $`F`$ with rows indexed by $`a`$ and columns indexed by $`n`$, form the $`n\times n`$ matrix $`M(x)`$ by placing row $`i`$ of $`s`$ at row $`e(i)`$ for $`i\in b`$ and row $`k`$ of $`x`$ at row $`e(k)`$ for $`k\in a`$, where $`b`$ and $`a`$ are viewed as the two summands of $`b\sqcup a`$, keeping the column indices unchanged. We write $`\phi^{\mathrm{row}}_{\chi,s}`$ for the standard row datum (the bijection $`e`$ is fixed), the complex-valued function defined by

```math
\phi^{\mathrm{row}}_{\chi,s}(x)=
\begin{cases}
\bigl(\chi(\det M(x))\bigr)^{-1}, & \text{if every entry of }M(x)\text{ lies in }O\text{ and }\det M(x)\in\mathrm{im}(O^\times\to F),\\
0, & \text{otherwise}.
\end{cases}
```

The determinant is computed in $`F`$, and the inverse in the first branch is taken in $`\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L50-L50)

```lean
/-- The function x ↦ χ⁻¹(det) of the square matrix with rows those of s and x, ordered by e, if
it lies in GL_n(O); 0 otherwise. -/
def stdRowDatum x := stdColDatum χ 1 ((s.fromRows x).submatrix e.symm id)
```
