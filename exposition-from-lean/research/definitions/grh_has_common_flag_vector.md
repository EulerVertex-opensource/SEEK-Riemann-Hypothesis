---
type: definition
title: "Common Flag Vector with Prescribed Coefficients"
status: draft
depends_on: [grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasCommonFlagVector"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "56-57"
  statement_hash: "4810db513e44"
  proof_hash: "9b8586a11890"
---

## Statement

Let $`R`$ be a commutative ring with involution, and let $`\mathfrak{s}`$ be a shape with data $`\rho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{z\}`$, $`I=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$, and $`A=\{0,\ldots,\rho\}`$ with its usual order. Write $`e_i`$ and $`e_i^*`$ for the labels in the first and last copies of $`\{0,\ldots,\rho-1\}`$. Let $`T\in R^{M\times M}`$, and let $`J`$ be the matrix on $`I`$ with middle block $`T`$, identity blocks pairing the first and last summands in both directions, and all other blocks zero. Let $`\gamma\in\mathrm{GL}_I(R)`$ satisfy $`\gamma^*J\gamma=J`$, where $`\gamma^*`$ denotes conjugate transpose. For $`B\in R^{I\times I}`$, let $`F(B)=B[\ast,f]\in R^{I\times A}`$ be its [frame image](grh_frame_image.md), $`F(B)_{u,i}=B_{u,f(i)}`$, where $`f(i)=e_i`$ for $`i<\rho`$ and $`f(\rho)=z`$.

For $`c,c'\in R`$ and $`a\in A`$, we say that $`\gamma`$ has a common flag vector at $`a`$ with coefficients $`(c,c')`$ when there are coefficient vectors $`x,y\colon A\to R`$ such that

```math
F(1_I)x=F(\gamma)y,\qquad x(a)=c,\qquad y(a)=c',\qquad
\forall b\in A\;\bigl(b>a\implies x(b)=0\ \land\ y(b)=0\bigr).
```

Here $`1_I`$ is the identity matrix on $`I`$, and the first equality is an equality of vectors in $`R^I`$ under ordinary matrix–vector multiplication. At $`a=\rho`$ the vanishing condition is vacuous. The common vector may be zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L56-L57)

```lean
/-- The frames f and γf satisfy fx = γfy for some coefficient vectors x, y that vanish at
indices above a and have x_a = c, y_a = c'. -/
def HasCommonFlagVector a := ∃ x y, frameImage 1 *ᵥ x = frameImage γ.1.1 *ᵥ y ∧ x a = c ∧ y a = c' ∧
  ∀ b > a, x b = 0 ∧ y b = 0
```
