---
type: lemma
title: "Characteristic polynomial coefficients under scalar multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "charpoly_smul_coeff"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "60-66"
---

## Statement

Let $`A`$ be a commutative ring, let $`n`$ be a finite index set of cardinality $`|n|`$, let $`a \in A`$, let $`M \in M_n(A)`$, and let $`k \in \mathbb{N}`$. Then the coefficient of $`X^k`$ in the characteristic polynomial of $`a M`$ satisfies

```math
[X^k]\mathrm{charpoly}(a M) = a^{|n| - k} \cdot [X^k]\mathrm{charpoly}(M),
```

where $`|n| - k`$ denotes truncated natural-number subtraction.

## Proof

If $`|n| < k`$, then both sides are $`0`$ because the characteristic polynomial of an $`|n| \times |n|`$ matrix has degree at most $`|n|`$ (trivial when $`A`$ is trivial). If $`k \le |n|`$, let $`m = |n| - k`$. By the expansion of the coefficients of the characteristic polynomial as signed sums of $`m \times m`$ principal minors (`Matrix.charpoly_coeff_eq_sum_minors`), each $`m \times m`$ principal submatrix of $`a M`$ equals $`a`$ times the corresponding submatrix of $`M`$, so its determinant scales by $`a^m`$. Factoring $`a^m = a^{|n|-k}`$ out of the sum gives the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L60-L66)

```lean
lemma charpoly_smul_coeff a (M : Matrix n n A) k :
    (a • M).charpoly.coeff k = a ^ (card n - k) * M.charpoly.coeff k := by
  by_cases! h : card n < k
  nontriviality; simp [*, coeff_eq_zero_of_natDegree_lt]
  rw [← Nat.sub_sub_self h]
  simp [charpoly_coeff_eq_sum_minors, Finset.mul_sum, submatrix_smul]
  grind [Finset.sum_congr]
```
