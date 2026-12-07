---
type: definition
title: "Gram matrix of the middle summand in the lattice basis"
status: draft
depends_on: [grh_lat_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.latMiddle"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "78-78"
  statement_hash: "c5e132af8f6f"
  proof_hash: "f84b8f55645f"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be a filling datum for $`(E,\mathfrak{s})`$, and let $`R`$ be a commutative ring. Write $`N_R`$ for the image in $`R`$ of the natural number $`N`$ of $`S`$ under the canonical map $`n\mapsto n\cdot 1_R`$.

We write $`T^{\mathrm{lat}}_{S,R}`$ for the square matrix over $`R`$ whose rows and columns are indexed by the disjoint union $`\kappa\sqcup\{z\}`$, given with respect to this decomposition by

```math
\begin{pmatrix}
D & c\\
c^{\mathsf T} & -N_R
\end{pmatrix},
```

where $`D`$ is diagonal with $`D_{k_0k_0}=0`$ and $`D_{ii}=1_R`$ for every $`i\in\kappa`$ with $`i\ne k_0`$. The column $`c`$ has entry $`-1_R`$ at $`k_0`$ and entry $`0`$ elsewhere. The lower-left block is the ordinary transpose of $`c`$, and the lower-right block is the $`1\times 1`$ matrix with entry $`-N_R`$. Thus $`T^{\mathrm{lat}}_{S,R}`$ is the [lattice-basis middle Gram matrix](grh_lat_middle_gram.md) $`T^{\mathrm{lat}}_{\mathfrak s}(N_R)`$.

In the lattice-basis interpretation for $`X_0\oplus Ez`$ over the finite adeles, the label $`k_0`$ represents the replacement vector $`(\bar\pi^\star)^{-1}e_{k_0}+N^{-1}z`$ of the lattice basis, where $`\bar\pi`$ is the conjugate generator of $`S`$ and $`\star`$ is CM conjugation, and the extra label represents $`z`$. The block formula defines the matrix over every commutative ring $`R`$, including when $`N_R=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L78-L78)

```lean
/-- For a commutative ring R, the Gram matrix over R of X₀ ⊕ Ez in the lattice basis, where
e_{k₀} is replaced by e_{k₀}/π̄ + z/N. -/
abbrev latMiddle := latMiddleGram 𝔰 (S.N : R)
```
