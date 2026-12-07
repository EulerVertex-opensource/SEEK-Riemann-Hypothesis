---
type: definition
title: "Evaluation of finitely supported matrix coefficients"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "relEval"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "39-39"
  statement_hash: "ec34a2866256"
  proof_hash: "c719a3a3f5d0"
---

## Statement

Let $`O`$ be a commutative ring, let $`\Gamma`$ be any set, let $`n`$ be a finite set, and let $`B`$ be an $`O`$-module. We write $`f\cdot c`$ for the evaluation defined below; the map $`f\mapsto(c\mapsto f\cdot c)`$ is linear over the matrix ring $`\mathrm{Mat}_{n\times n}(O)`$. Its domain is the module of finitely supported functions $`f\colon\Gamma\to\mathrm{Mat}_{n\times n}(O)`$, with matrices acting by pointwise left multiplication. Its codomain is the module of $`O`$-linear maps from $`(B^n)^\Gamma`$ to $`B^n`$, with matrices acting on the output of each map. Here $`B^n`$ is the module of functions $`n\to B`$, and $`(B^n)^\Gamma`$ contains all functions $`\Gamma\to B^n`$. For each $`f`$, the $`O`$-linear map $`c\mapsto f\cdot c`$ is defined by the following formula for every $`c\colon\Gamma\to B^n`$ and every $`i\in n`$:

```math
(f\cdot c)_i
=\sum_{\gamma\in\mathrm{supp}(f)}\sum_{j\in n}
 f(\gamma)_{ij}\cdot c(\gamma)_j.
```

The support consists of the indices where $`f(\gamma)`$ is a nonzero matrix, and each summand uses the $`O`$-scalar action on $`B`$. An empty sum is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L39-L39)

```lean
/-- For a finitely supported f from Γ to n × n matrices over O, the O-linear map c ↦ Σ_γ
f(γ)c(γ) from functions Γ → B^n to B^n. -/
@[simp] def relEval := bilinearCombination (Matrix n n O) O (α := Γ) (M := n → B).flip
```
