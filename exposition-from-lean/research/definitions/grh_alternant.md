---
type: definition
title: "Alternant of a complex tuple"
status: draft
depends_on: [lib_alternant]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.alternant"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "66-67"
  statement_hash: "3b2fff84f1da"
  proof_hash: "4441a9308d83"
---

## Statement

Let $`N\in\mathbb N`$, let $`x=(x_i)_{0\le i< N}`$ be an $`N`$-tuple of complex numbers, and let $`\ell\colon\mathbb N\to\mathbb N`$. We write $`\mathrm{Alt}_N(x,\ell)`$ for the complex number

```math
\mathrm{Alt}_N(x,\ell)=
\begin{cases}
\det\!\left[x_i^{\,\ell(N-1-j)+j}\right]_{0\le i,j< N}, & \ell(N)=0,\\
0, & \ell(N)\ne 0.
\end{cases}
```

The row index $`i`$ and column index $`j`$ start at zero. For each column, $`N-1-j`$ is its reversed index and is nonnegative. Powers use natural-number exponents, with $`x_i^0=1`$ even when $`x_i=0`$. When $`N=0`$, the matrix is empty and its determinant is $`1`$, so the value is $`1`$ if $`\ell(0)=0`$ and $`0`$ otherwise.


## Relation to the standard definition

Write $`\alpha_j=\ell(j-1)+N-j`$ for $`1\le j\le N`$. Column $`j`$ of the matrix above is column $`N-j`$ of the matrix $`(x_{i-1}^{\alpha_{j'}})_{1\le i,j'\le N}`$, so reversing the order of the columns gives $`\mathrm{Alt}_N(x,\ell)=(-1)^{N(N-1)/2}a_\alpha(x_0,\dots,x_{N-1})`$ when $`\ell(N)=0`$, with $`a_\alpha`$ the alternant of [Alternants](../library/macdonald_symmetric_functions/definitions/lib_alternant.md) $`a_\alpha`$ and the alternant $`a_{\lambda+\delta}`$ of a partition. When $`\ell`$ is a partition $`\lambda`$, written $`\lambda_j=\ell(j-1)`$, the condition $`\ell(N)=0`$ says that $`\lambda`$ has length at most $`N`$, and then $`\mathrm{Alt}_N(x,\ell)=(-1)^{N(N-1)/2}a_{\lambda+\delta}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L66-L67)

```lean
/-- For x in ℂ^N and l : ℕ → ℕ, the alternant det(x_i^{l(N−1−j)+j}), 0 ≤ i, j < N, if l(N) = 0,
and zero otherwise. -/
def PolyRep.alternant (x : Fin N → ℂ) (l : ℕ → ℕ) :=
  ite (l N = 0) (det (of fun i j ↦ x i ^ (l j.rev + j))) 0
```
