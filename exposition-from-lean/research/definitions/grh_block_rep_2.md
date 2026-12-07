---
type: definition
title: "Block representations with inverse cyclotomic twists"
status: draft
depends_on: [grh_row_block_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "blockRep"
  module: "New.Selmer.BlocksAndCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/BlocksAndCocycles.lean"
  lines: "50-51"
  statement_hash: "e46886e5666a"
  proof_hash: "4d6b5756fc3c"
---

## Statement

Let $`d`$ be a finite index set, let $`t,\ell\in\mathbb N`$ with $`\ell`$ prime, and let $`E`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`O`$ be a coefficient ring, meaning the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed algebraic closure of $`\mathbb Q_\ell`$. Write $`\Gamma=\mathrm{Gal}(\Omega/E)`$ for the automorphisms fixing the chosen image of $`E`$. Fix a monoid homomorphism $`T\colon\Gamma\to\mathrm{Mat}_{d\times d}(O)`$, where the codomain uses matrix multiplication.

The blocks are indexed by $`i\in\{\ast\}\sqcup\{0,\ldots,t-1\}`$, with [block index sets](grh_row_block_index.md) $`I_\ast=d`$ and $`I_e=\mathbf 1`$, a one-point set, for $`e\in\{0,\ldots,t-1\}`$. Let $`\chi_{\ell,O}\colon\Gamma\to O^\times`$ be the $`\ell`$-adic cyclotomic character with values mapped to $`O^\times`$ by the coefficient map $`\mathbb Z_\ell\to O`$. We write $`\rho^T_i\colon\Gamma\to\mathrm{Mat}_{I_i\times I_i}(O)`$ for the monoid homomorphism with value at $`g\in\Gamma`$ given by

```math
\rho^T_i(g)=
\begin{cases}
T(g) & \text{if } i=\ast,\\
\bigl[\chi_{\ell,O}(g)^{-e}\bigr] & \text{if } i=e\in\{0,\ldots,t-1\}.
\end{cases}
```

In the second branch, the sole matrix entry is the $`e`$-th power of the inverse character value, viewed in $`O`$; this block is the Tate twist $`O(-e)`$. Each block map preserves the identity and multiplication. When $`t=0`$, only the distinguished block $`\ast`$ occurs.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/BlocksAndCocycles.lean#L50-L51)

```lean
/-- Family of block representations of Gal(Ω/E) over O: T for the distinguished block and the
character cyc^{-e} for the block e<t. -/
def blockRep : ∀ i, Gal(Ω/E) →* Matrix (@RowBlockIndex d t i) (RowBlockIndex d i) O
  | none => T | .some e => tateTwist ℓ E _ e
```
