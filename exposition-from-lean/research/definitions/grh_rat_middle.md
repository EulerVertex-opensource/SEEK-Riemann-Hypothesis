---
type: definition
title: "Standard Gram matrix of the middle summand"
status: draft
depends_on: [grh_middle_gram, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.ratMiddle"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "74-74"
  statement_hash: "441f4f19a8a1"
  proof_hash: "3d422e535536"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](grh_filling_2.md) for $`E`$ and $`\mathfrak{s}`$, and let $`R`$ be a commutative ring. Let $`N`$ be the prime of $`S`$ and let $`N_R`$ be its image under the canonical map $`\mathbb N\to R`$.

We write $`T_{S,R}`$ for the matrix with rows and columns indexed by $`\kappa\sqcup\{z\}`$, where $`z`$ is the extra index from the singleton summand, defined in this block decomposition by

```math
T_{S,R}=\begin{pmatrix}I_\kappa&0\\0&-N_R\end{pmatrix}.
```

Thus the diagonal entry is $`1_R`$ at each index in $`\kappa`$ and $`-N_R`$ at $`z`$, and every off-diagonal entry is $`0_R`$. In other words, $`T_{S,R}`$ is the [block-diagonal middle Gram matrix](grh_middle_gram.md) $`T_N=\mathrm{diag}(I_\kappa,-N)`$ with $`N`$ viewed in $`R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L74-L74)

```lean
/-- For a commutative ring R, the diagonal Gram matrix over R of X₀ ⊕ Ez in the standard basis:
1 on κ and −N at z. -/
abbrev ratMiddle := 𝔰.middleGram (S.N : R)
```
