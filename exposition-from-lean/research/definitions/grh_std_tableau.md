---
type: definition
title: "Finite Type of Tableaux in the Chosen Standard Set"
status: draft
depends_on: [grh_is_std_tableau_set, grh_minor_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "StdTableau"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "80-80"
  statement_hash: "82fb19b75555"
  proof_hash: "a7ea0e4c42cf"
uses_definitions: []
---

## Statement

Let $`m`$ be a set, $`N\in\mathbb N`$, and $`k\colon\mathbb N\to\mathbb N`$. Write $`\mathrm{Fin}(d)=\{0,\ldots,d-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$. A filling $`T`$ assigns an entry $`T(h,j,a)\in m`$ to each $`h\in\mathrm{Fin}(N)`$, $`j\in\mathrm{Fin}(k(h))`$, and $`a\in\mathrm{Fin}(h)`$. There are no ordering or distinctness conditions on these entries.

Recall that a finite set $`S`$ of fillings is a [standard tableau set](grh_is_std_tableau_set.md) for $`(m,N,k)`$ when both of the following conditions hold.

1. For every commutative ring $`R`$, let $`v_R(T)\in R[y_{b,i}\mid b\in m,\ i\in\mathbb N]`$ be the product, over $`h\in\mathrm{Fin}(N)`$ and $`j\in\mathrm{Fin}(k(h))`$, of the [polynomial](grh_minor_2.md) $`h\times h`$ minor on the row tuple $`a\mapsto T(h,j,a)`$ and the first $`h`$ columns. The family $`(v_R(T))_{T\in S}`$ is $`R`$-linearly independent, and for every filling $`T`$, the polynomial $`v_R(T)`$ belongs to the $`R`$-submodule spanned by $`\{v_R(U)\mid U\in S\}`$.
2. For every $`M\in\mathbb N`$, every bijection $`e\colon\mathrm{Fin}(M)\to m`$, and every function $`x\colon m\to\mathbb C`$, one has

```math
\left(\sum_{T\in S}\prod_{h\in\mathrm{Fin}(N)}\prod_{j\in\mathrm{Fin}(k(h))}\prod_{a\in\mathrm{Fin}(h)} x(T(h,j,a))\right) A_M(x\circ e,0)
= A_M(x\circ e,\ell),
\qquad
\ell(t)=\sum_{\substack{h\in\mathbb N\\t< h< N}} k(h).
```

Here $`0`$ denotes the identically zero function. For $`u\colon\mathrm{Fin}(M)\to\mathbb C`$ and $`q\colon\mathbb N\to\mathbb N`$, the alternant $`A_M(u,q)`$ is zero if $`q(M)\ne 0`$. If $`q(M)=0`$, it is the determinant of the matrix with entry $`u(i)^{q(M-1-j)+j}`$ in row $`i`$ and column $`j`$, for $`i,j\in\mathrm{Fin}(M)`$. The empty determinant and empty products are $`1`$, and empty sums are $`0`$.

Let $`S_*`$ be the finite set chosen by Hilbert's $`\varepsilon`$-operator for this condition: it is a standard tableau set for $`(m,N,k)`$ if one exists, and an unspecified finite set of fillings otherwise. We write $`\mathcal T^{\mathrm{std}}(m,N,k)`$ for the set of fillings $`T`$ with $`T\in S_*`$, the chosen standard tableaux. It is a finite set, and it is defined for arbitrary $`m`$, $`N`$, and $`k`$ as above.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L80-L80)

```lean
/-- The finite type of fillings belonging to the chosen standard set for rows m and column data
N,k. -/
def StdTableau m N k := {T // T ∈ epsilon (@IsStdTableauSet m N k)} deriving Fintype
```
