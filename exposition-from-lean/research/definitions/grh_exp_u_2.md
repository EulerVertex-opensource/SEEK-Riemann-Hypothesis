---
type: definition
title: "Matrix exponential into the unitary group of a matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "expU"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "27-29"
  statement_hash: "9f4cc64a74a6"
  proof_hash: "33ee235ac11f"
---

## Statement

Let $`n`$ be a finite index set and let $`J\in\mathbb C^{n\times n}`$ be arbitrary. Write $`A^*`$ for the conjugate transpose of a matrix $`A`$. The domain is the real vector subspace
```math
\mathfrak u(J)=\{X\in\mathbb C^{n\times n}:X^*J+JX=0\},
```
of infinitesimal isometries of $`J`$, and the codomain is the subgroup
```math
U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}.
```
For each $`X\in\mathfrak u(J)`$, we write $`\exp X\in U(J)`$ for the element of $`U(J)`$ whose matrix is $`\exp X=\sum_{k=0}^{\infty}X^k/k!`$. As an element of $`\mathrm{GL}_n(\mathbb C)`$ it is the invertible matrix $`\exp X`$ with inverse matrix $`\exp(-X)`$. It lies in $`U(J)`$ by the identity $`(\exp X)^*J\exp X=J`$. Indeed, $`X^*J=J(-X)`$ gives $`(X^*)^kJ=J(-X)^k`$ for every $`k\ge 0`$ by induction. Summing the exponential series gives $`(\exp X)^*J=J\exp(-X)`$, and $`\exp(-X)\exp X=I`$ gives the required identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L27-L29)

```lean
/-- For X with X*J+JX=0, the matrix exponential exp X as an element of the group U(J). -/
@[simps! coe_val] def expU {J} (X : @unitaryLie n _ J) : U J := ⟨X.1.isUnit_exp.unit, by
  simpa [U, ← exp_conjTranspose] using! SemiconjBy.exp_neg_mul_mul_exp_eq_self
    (neg_mul _ J ▸ eq_neg_of_add_eq_zero_right X.2 :)⟩
```
