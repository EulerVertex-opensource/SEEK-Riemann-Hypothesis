---
type: lemma
title: "The cocycle identity as a system of matrix relations"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_obeying, grh_cocycle_rels]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_obeying_cocycleRels"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "97-98"
  statement_hash: "727079f39343"
  proof_hash: "b563ce082069"
---

## Statement

Let $`O`$ be a commutative ring, $`n`$ a finite index set, $`B`$ an $`O`$-module, and $`\Gamma`$ a set equipped with a multiplication. Write $`B^n`$ for the functions $`n\to B`$ and $`\mathrm{Mat}_n(O)`$ for the matrices indexed by $`n\times n`$. Let $`c\colon\Gamma\to B^n`$ and $`\rho\colon\Gamma\to\mathrm{Mat}_n(O)`$ be arbitrary functions. For $`x\in\Gamma`$ and $`A\in\mathrm{Mat}_n(O)`$, write $`\delta_x(A)`$ for the finitely supported function taking value $`A`$ at $`x`$ and zero elsewhere. With $`I`$ the identity matrix, let $`\mathrm{Rel}(\rho)`$ be the set of [cocycle relations](../definitions/grh_cocycle_rels.md)
```math
\mathrm{Rel}(\rho)=\{\delta_{gh}(I)-\delta_g(I)-\delta_h(\rho(g))\mid g,h\in\Gamma\}.
```
For a set $`R`$ of finitely supported matrix-valued functions on $`\Gamma`$, let $`R^\perp_B`$ be the [submodule](../definitions/grh_obeying.md) of functions $`d\colon\Gamma\to B^n`$ satisfying $`f\cdot d=\sum_{x\in\mathrm{supp}(f)} f(x)\cdot d(x)=0`$ for every $`f\in R`$, where $`(A\cdot v)_i=\sum_{j\in n}A_{ij}v_j`$ uses the scalar action of $`O`$ on $`B`$. Then
```math
c\in\mathrm{Rel}(\rho)^\perp_B
\quad\Longleftrightarrow\quad
\forall g,h\in\Gamma,\quad c(gh)=c(g)+\rho(g)\cdot c(h).
```

## Proof

For $`f=\delta_{gh}(I)-\delta_g(I)-\delta_h(\rho(g))`$, linearity of the evaluation in $`f`$ gives $`f\cdot c=c(gh)-c(g)-\rho(g)\cdot c(h)`$, also when $`gh`$, $`g`$ and $`h`$ are not distinct. So $`c`$ obeys every cocycle relation exactly when the cocycle identity holds for all $`g,h\in\Gamma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L97-L98)

```lean
lemma mem_obeying_cocycleRels [Mul Γ] {ρ : Γ → Matrix n n O} : c ∈ obeying (cocycleRels ρ) B ↔ ∀ g
  h, c (g * h) = c g + ρ g • c h := by aesop (add simp [obeying, cocycleRels, sub_eq_iff_eq_add'])
```
