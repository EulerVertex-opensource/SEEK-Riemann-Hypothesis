---
type: lemma
title: "Homogeneity of the Schur matrix under blockwise scaling"
status: draft
source:
  kind: note
depends_on: [grh_schur_mul_left, grh_schur_diagonal_eq_prod]
uses_definitions: [grh_schur_2, grh_rank_at, grh_weyl_index_fam, grh_fits_ranks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_smul"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "179-180"
  statement_hash: "59c297e3ab6f"
  proof_hash: "b2a486d22176"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ and $`n'_\tau`$ be finite index sets. Let $`\kappa:\Phi\times\mathbb N\to\mathbb N`$ and write $`r_\tau=|n_\tau|`$ and $`r'_\tau=|n'_\tau|`$. Assume that for every $`\tau`$ we have $`r_\tau\le r'_\tau`$ and that $`\kappa(\tau,a)=0`$ for all natural numbers $`a`$ with $`r_\tau< a< r'_\tau`$.

For every family of scalars $`t:\Phi\to R`$ and every family of matrices $`z_\tau\in R^{n'_\tau\times n_\tau}`$, the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa`$ satisfies

```math
S_\kappa\bigl((t(\tau)z_\tau)_{\tau\in\Phi}\bigr)
=\left(\prod_{\tau\in\Phi} t(\tau)^{\sum_{0\le a< r'_\tau} a\,\kappa(\tau,a)}\right)S_\kappa(z).
```

The rows and columns of both matrices are indexed by the [index sets](../definitions/grh_weyl_index_fam.md) $`I_{n',\kappa}`$ and $`I_{n,\kappa}`$, respectively. Such an index chooses, at every $`\tau`$, a filling in the corresponding chosen standard tableau set with heights below the cardinality of the row set and multiplicity $`\kappa(\tau,a)`$ at height $`a`$. Empty sums are zero, empty products are one, and $`t(\tau)^0=1`$ even when $`t(\tau)=0`$.

## Proof

Write $`t(\tau)z_\tau=D_\tau z_\tau`$ with $`D_\tau=\mathrm{diag}(x_\tau)`$ the diagonal matrix on $`n'_\tau`$ given by the constant function $`x_\tau(b)=t(\tau)`$ for all $`b\in n'_\tau`$. Since $`\Phi`$ is finite, each $`n_\tau`$ and $`n'_\tau`$ is finite, each $`D_\tau`$ is square on $`n'_\tau`$, and the rank and intermediate-vanishing conditions hold at every $`\tau\in\Phi`$, the [compatibility of Schur matrices with left multiplication](grh_schur_mul_left.md) gives $`S_\kappa\bigl((t(\tau)z_\tau)_{\tau\in\Phi}\bigr)=S_\kappa(D)S_\kappa(z)`$. Applying the formula for the [Schur matrix of a family of diagonal matrices](grh_schur_diagonal_eq_prod.md) to the finite row sets $`n'_\tau`$, multiplicities $`\kappa(\tau,\cdot)`$, and diagonal entries $`x_\tau`$ (which requires no rank hypothesis) shows that $`S_\kappa(D)`$ is diagonal, indexed by $`I_{n',\kappa}`$, with $`i`$-th diagonal entry

```math
\prod_{\tau\in\Phi}\prod_{0\le a< r'_\tau}\prod_{0\le j<\kappa(\tau,a)}\prod_{0\le s< a} x_\tau\bigl(T^i_\tau(a,j,s)\bigr).
```

Because $`x_\tau`$ takes the constant value $`t(\tau)`$, each inner product over $`0\le s< a`$ is $`t(\tau)^a`$, each product over $`0\le j<\kappa(\tau,a)`$ is $`(t(\tau)^a)^{\kappa(\tau,a)}=t(\tau)^{a\,\kappa(\tau,a)}`$, and the product over $`0\le a< r'_\tau`$ is $`t(\tau)^{\sum_{0\le a< r'_\tau} a\,\kappa(\tau,a)}`$ (with empty sums $`0`$, empty products $`1`$, and $`t(\tau)^0=1`$). Hence every diagonal entry of $`S_\kappa(D)`$ equals $`c=\prod_{\tau\in\Phi} t(\tau)^{\sum_{0\le a< r'_\tau}a\,\kappa(\tau,a)}`$, so $`S_\kappa(D)`$ is $`c`$ times the identity matrix on $`I_{n',\kappa}`$ and $`S_\kappa(D)S_\kappa(z)=c\,S_\kappa(z)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L179-L180)

```lean
lemma schur_smul : (schur κ fun τ ↦ t τ • z τ) = (∏ τ, t τ ^ ∑ i ∈ range (rankAt n' τ), i * κ τ i) •
    schur κ z := by simp [smul_eq_diagonal_mul, schur_mul_left h, sum_range]
```
