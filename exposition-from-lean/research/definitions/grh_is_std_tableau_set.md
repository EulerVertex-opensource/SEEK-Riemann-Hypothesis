---
type: definition
title: "Standard tableau sets"
status: draft
depends_on: [grh_tableau, grh_tableau_poly, grh_alternant]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsStdTableauSet"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "72-76"
  statement_hash: "63e8991a9a2c"
  proof_hash: "506fd49774da"
---

## Statement

Let $`m`$ be a set, let $`N\in\mathbb N`$, and let $`k:\mathbb N\to\mathbb N`$. A [tableau](grh_tableau.md) $`T`$ assigns an entry $`T(h,j,a)\in m`$ to each $`h< N`$, $`j< k(h)`$, and $`a< h`$ (all natural numbers). The entries may repeat and are subject to no ordering condition. We say that a finite set $`s`$ of these tableaux is a standard tableau set for $`(m,N,k)`$ if both of the following conditions hold.

1. For every commutative ring $`R`$, let $`R[Y_{u,b}\mid u\in m,\ b\in\mathbb N]`$ be the polynomial ring in the indicated commuting indeterminates. For each tableau $`T`$, define its minor product, the [tableau polynomial](grh_tableau_poly.md) $`\Delta_T`$ over $`R`$ (with the identity row map), by

   $`\displaystyle \Delta_T=\prod_{0\le h< N}\prod_{0\le j< k(h)} \det\bigl(Y_{T(h,j,a),b}\bigr)_{0\le a,b< h}.`$

   The family $`(\Delta_T)_{T\in s}`$ indexed by the elements of $`s`$ is linearly independent over $`R`$, and for every tableau $`T`$, the polynomial $`\Delta_T`$ belongs to the $`R`$-linear span of $`\{\Delta_U:U\in s\}`$.

2. For every $`M\in\mathbb N`$, every bijection $`e:\{0,\ldots,M-1\}\to m`$, and every function $`x:m\to\mathbb C`$, one has

```math
\left(\sum_{T\in s}\prod_{0\le h< N}\prod_{0\le j< k(h)}\prod_{0\le a< h}x\bigl(T(h,j,a)\bigr)\right)
\mathrm{Alt}_M(x\circ e,\mathbf 0)=\mathrm{Alt}_M(x\circ e,\ell),
```

where $`\mathbf 0:\mathbb N\to\mathbb N`$ is the constant zero function and $`\ell(q)=\sum_{q< h< N}k(h)`$ for each $`q\in\mathbb N`$, with the sum over natural numbers $`h`$. For $`y:\{0,\ldots,M-1\}\to\mathbb C`$ and $`f:\mathbb N\to\mathbb N`$, the [alternant](grh_alternant.md) is

```math
\mathrm{Alt}_M(y,f)=
\begin{cases}
\det\bigl(y(i)^{f(M-1-j)+j}\bigr)_{0\le i,j< M}, & f(M)=0,\\
0, & f(M)\ne 0.
\end{cases}
```

Here $`M-1-j`$ is the reversed column index for $`0\le j< M`$. Empty sums are $`0`$, and empty products and determinants of $`0\times 0`$ matrices are $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L72-L76)

```lean
/-- The minor products of s form a basis of the span of all minor products over every commutative
ring, and Σ_{T∈s} x^T times a_0(x) equals a_l(x), l(j) = Σ_{j<h<N} k(h), a the alternant
`PolyRep.alternant`. -/
def IsStdTableauSet (s : Finset (Tableau m N k)) :=
  (∀ R [CommRing R], let v (T : Tableau m N k) := tableauPoly R id T
  LinearIndepOn R v s ∧ ∀ T, v T ∈ Submodule.span R (v '' s)) ∧ ∀ M (e : Fin M ≃ m) x, (∑ T ∈ s,
  ∏ h, ∏ j, ∏ a, x (T h j a)) * PolyRep.alternant (x ∘ e) 0 =
  PolyRep.alternant (x ∘ e) (∑ h ∈ Ioo · N, k h)
```
