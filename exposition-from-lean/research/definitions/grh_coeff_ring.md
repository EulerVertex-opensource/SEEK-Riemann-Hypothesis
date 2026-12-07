---
type: definition
title: "Coefficient rings of finite Galois extensions of $\\mathbb Q_\\ell$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CoeffRing"
  module: "Lib.General.NumberTheory.StableLattice"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/StableLattice.lean"
  lines: "38-40"
  statement_hash: "3a0d6aff705c"
  proof_hash: "518da58c124f"
---

## Statement

Let $`\ell\in\mathbb N`$ be prime, and write $`L=\overline{\mathbb Q}_\ell`$ for the chosen algebraic closure of $`\mathbb Q_\ell`$. Let $`\mathcal O_L`$ be the integer subring of the valuation associated with the norm on $`L`$, that is, $`\{x\in L:\|x\|\le 1\}`$. It is viewed as a $`\mathbb Z_\ell`$-subalgebra of $`L`$: the canonical image of each $`a\in\mathbb Z_\ell`$ lies in it, because the algebra map preserves the norm and $`\|a\|\le 1`$ for $`\ell`$-adic integers.

For each finite Galois intermediate field $`\mathbb Q_\ell\subseteq K\subseteq L`$, let $`K_{\mathbb Z_\ell}`$ be $`K`$ regarded as a $`\mathbb Z_\ell`$-subalgebra of $`L`$ by restricting scalars from $`\mathbb Q_\ell`$ to $`\mathbb Z_\ell`$. We write
```math
\mathrm{Coef}_\ell=\bigl\{A\text{ a }\mathbb Z_\ell\text{-subalgebra of }L:\exists\,K\text{ a finite Galois intermediate field of }L/\mathbb Q_\ell,\ A=\mathcal O_L\cap K_{\mathbb Z_\ell}\bigr\}.
```
The intersection is taken in the lattice of $`\mathbb Z_\ell`$-subalgebras and equals $`\{x\in K:\|x\|\le 1\}`$. An element of $`\mathrm{Coef}_\ell`$ is a subalgebra $`A`$ lying in the displayed range; its elements are called coefficient rings.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/StableLattice.lean#L38-L40)

```lean
/-- Rings of integers of finite Galois extensions of `ℚ_ℓ` inside `ℚ̄_ℓ`. -/
abbrev CoeffRing : Type := range fun K : FiniteGaloisIntermediateField ℚ_[ℓ] (PadicAlgCl ℓ) ↦
    ⟨NormedField.valuation.integer.1, ((norm_algebraMap' ..).trans_le ·.2)⟩ ⊓
    K.toSubalgebra.restrictScalars ℤ_[ℓ]
```
