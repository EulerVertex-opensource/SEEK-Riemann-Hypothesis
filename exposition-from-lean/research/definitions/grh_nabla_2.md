---
type: definition
title: "Submodule of Borel semi-invariant matrix polynomials"
status: draft
depends_on: [grh_borel_mul]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "nabla"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "57-58"
  statement_hash: "affb685044f8"
  proof_hash: "7f305a0d591b"
---

## Statement

Let $`R`$ be a commutative ring, let $`m`$ and $`\Phi`$ be sets, let $`c\colon m\to\Phi`$ be a row colouring, and let $`\ell\colon\Phi\times\mathbb N\to\mathbb N`$ have finite support. Write $`R[y_{a,j}\mid a\in m,\ j\in\mathbb N]`$ for the polynomial ring in row- and column-indexed variables. Introduce independent indeterminates $`\beta_{\tau,i,j}`$ for all $`\tau\in\Phi`$ and $`i,j\in\mathbb N`$, and work in $`R[\beta][y]`$, with $`R[\beta]`$ embedded as constant polynomials in the $`y`$ variables. Define the substituted array, the [row-coloured Borel product](grh_borel_mul.md) $`y\cdot_c\beta`$, by
```math
(y\cdot_c\beta)_{a,j}=\sum_{i=0}^{j} y_{a,i}\,\beta_{c(a),i,j}.
```
Only the upper triangular entries of each colour's array occur in this substitution. We write $`\nabla_c(\ell)`$ for the submodule consisting of those $`f\in R[y_{a,j}\mid a\in m,\ j\in\mathbb N]`$ for which the following is a polynomial identity in $`R[\beta][y]`$.
```math
f(y\cdot_c\beta)=\left(\prod_{(\tau,i)\in\mathrm{supp}(\ell)}\beta_{\tau,i,i}^{\ell(\tau,i)}\right) f(y).
```
Here $`f(y)`$ is the image of $`f`$ under coefficient extension from $`R`$ to $`R[\beta]`$, and the empty product is $`1`$. The two sides define $`R`$-linear maps on $`R[y_{a,j}\mid a\in m,\ j\in\mathbb N]`$. Their equalizer is an $`R`$-submodule with addition and scalar multiplication inherited from $`R[y_{a,j}\mid a\in m,\ j\in\mathbb N]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L57-L58)

```lean
/-- For a row colouring c and weight l, the module of Borel semi-invariants: polynomials f with
f(yβ) = ∏β_{τ,ii}^{l(τ,i)} f(y) for generic upper triangular matrices β_τ, one per colour. -/
def nabla (l : Φ × ℕ →₀ ℕ) : Submodule R (MatrixPoly m R) := (aeval (borelMul c (C ∘ @X R _ _)
  X)).toLinearMap.eqLocus ((l.prod fun p ↦ (@X R _ _ (p.1, p.2, p.2) ^ ·)) • (aeval X).toLinearMap)
```
