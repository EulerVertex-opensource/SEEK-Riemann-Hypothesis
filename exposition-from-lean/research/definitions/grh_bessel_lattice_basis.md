---
type: definition
title: "Change-of-basis matrix to the Bessel lattice basis (e_a; x_i (i≠k₀), v, z; e*_a)"
status: draft
depends_on: [grh_bessel_index, grh_middle_base_change, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselLatticeBasis"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "33-37"
  statement_hash: "bae8f1687253"
  proof_hash: "b030fc7e1ad0"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring with involution $`r\mapsto\bar r`$, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md) with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$ and a distinguished index $`k_0\in\kappa`$, and let $`p\in R^\times`$ be a unit. Let $`I=I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ be the [Bessel index set](grh_bessel_index.md) of $`\mathfrak s`$.

We write $`B^{\mathrm{lat}}(p)\in\mathrm{GL}_I(R)`$ for the change-of-basis matrix to the Bessel lattice basis: the invertible matrix with underlying matrix $`M`$ and inverse $`M'`$, where, in the block order of $`I`$,

```math
M=\begin{pmatrix}1&0&0\\0&Z&0\\0&0&1\end{pmatrix},\qquad
Z=\begin{pmatrix}\mathrm{diag}_{k_0}(\bar p^{-1})&0\\C&1\end{pmatrix}.
```

The middle block $`Z`$ is indexed by $`\kappa\sqcup\{z\}`$. Here $`\mathrm{diag}_{k_0}(c)`$ is the diagonal matrix with entry $`c`$ at $`k_0`$ and $`1`$ elsewhere, and $`C`$ is the $`1\times\kappa`$ row (indexed by $`\{z\}\times\kappa`$) with entry $`(p\bar p)^{-1}`$ at column $`k_0`$ and $`0`$ elsewhere. Thus $`Z`$ fixes every column $`j\ne k_0`$ (the vector $`x_j`$). Its column $`k_0`$ has $`\bar p^{-1}`$ in the $`\kappa`$-row $`k_0`$ and $`(p\bar p)^{-1}`$ in the row $`z`$. Its column $`z`$ is the vector $`z`$. The outer blocks are identities on the parts indexed by the $`e_a`$ and by the $`e_a^*`$. So the columns of $`M`$, in standard coordinates, are $`e_a`$; $`x_j`$ ($`j\ne k_0`$); $`v=x_{k_0}/\bar p+z/(p\bar p)`$; $`z`$; $`e_a^*`$.

The inverse is

```math
M'=\begin{pmatrix}1&0&0\\0&W&0\\0&0&1\end{pmatrix},\qquad
W=\begin{pmatrix}\mathrm{diag}_{k_0}(\bar p)&0\\-\bar p\,C&1\end{pmatrix}.
```

Here the first block column of $`W`$ is the [middle base-change matrix](grh_middle_base_change.md) $`B^{\mathrm{lat}}(p)^{-1}|_{X_0}`$, the $`(\kappa\sqcup\{z\})\times\kappa`$ matrix with top block $`\mathrm{diag}_{k_0}(\bar p)`$ and bottom row equal to $`-p^{-1}`$ at column $`k_0`$ and $`0`$ elsewhere; the second block column is the column $`z`$ of the identity. It is required that $`MM'=1`$ and $`M'M=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L33-L37)

```lean
/-- The invertible matrix whose columns are the basis e_a; x_i (i ≠ k₀), v, z; e*_a in standard
coordinates, where v = x_{k₀}/p̄ + z/(p p̄). -/
def besselLatticeBasis : GL 𝔰.BesselIndex
  R := by use fromBlocks 1 0 0 (((scaleAt (star p⁻¹.1) 𝔰.k₀).fromBlocks 0 (of fun _ j ↦ ite (j =
  𝔰.k₀) ↑(p * star p)⁻¹ 0) 1).fromBlocks 0 0 1), fromBlocks 1 0 0 (((middleBaseChange 𝔰 p).fromCols
  (fromRows 0 1)).fromBlocks 0 0 1) <;> simp [middleBaseChange, ← star_mul,
  mul_right_comm _ p⁻¹.1] <;> grind
```
