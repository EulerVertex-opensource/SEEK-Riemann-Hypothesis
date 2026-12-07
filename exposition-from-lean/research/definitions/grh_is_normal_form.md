---
type: definition
title: "Normal form from a given frame index"
status: draft
depends_on: [grh_has_common_flag_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsNormalForm"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "61-62"
  statement_hash: "5105fd6325be"
  proof_hash: "11ea585c568b"
---

## Statement

Let $`R`$ be a commutative ring with involution $`c\mapsto\bar c`$. Fix a shape consisting of a natural number $`\rho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ for the middle index set, where $`z`$ labels the additional coordinate, and set $`B=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`R`$. In the displayed block order on $`B`$, put
```math
J=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix}.
```
Let $`j\in\mathbb N`$ and $`\gamma\in\mathrm{GL}_B(R)`$ satisfy $`\gamma^*J\gamma=J`$, where $`\gamma^*`$ is the conjugate transpose. Let $`F`$ be the matrix of the ordered coordinate frame $`(e_1,\ldots,e_\rho,z)`$ in $`R^B`$, where the $`e_i`$ come from the first block and $`z`$ is the additional middle coordinate vector. Its columns are indexed from zero by $`\{0,\ldots,\rho\}`$.

We say that $`\gamma`$ is in normal form from index $`j`$ when there exists a single $`c\in R`$ with $`c\bar c=1`$ such that for every $`a\in\{0,\ldots,\rho\}`$ with $`a\ge j`$, there exist coefficient vectors $`x,y\in R^{\{0,\ldots,\rho\}}`$ satisfying
```math
Fx=(\gamma F)y,\qquad x_a=c,\qquad y_a=1,\qquad x_b=y_b=0\quad\text{for every }b\in\{0,\ldots,\rho\}\text{ with }b>a,
```
that is, $`\gamma`$ [has a common flag vector](grh_has_common_flag_vector.md) at $`a`$ with coefficients $`(c,1)`$. The coefficient vectors may depend on $`a`$. If $`j>\rho`$, the index condition is vacuous and $`c=1`$ witnesses the predicate.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L61-L62)

```lean
/-- For one c with c c̄ = 1 and every index a ≥ j (counted from 0), the flags of f and γf share
a vector with leading coefficients c and 1 at a. -/
def IsNormalForm (j : ℕ) (γ : T.G) := ∃ c, c * star c = 1 ∧ ∀ a, j ≤ a.1 →
  HasCommonFlagVector γ c 1 a
```
