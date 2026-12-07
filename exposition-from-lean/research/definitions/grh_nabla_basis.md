---
type: definition
title: "Blockwise product of tableau minors"
status: draft
depends_on: [grh_weyl_index_fam, grh_tableau_poly, grh_is_std_tableau_set, grh_alternant]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "nablaBasis"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "106-106"
  statement_hash: "05541ad4af0f"
  proof_hash: "2c21a71a81fa"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set of places, and for each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite row set and $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ a column multiplicity function. Put $`r_\tau=|n_\tau|`$ and $`B=\coprod_{\tau\in\Phi}n_\tau`$. A filling at $`\tau`$ assigns an element $`T(h,j,a)\in n_\tau`$ to each $`0\le h< r_\tau`$, $`0\le j<\kappa_\tau(h)`$, and $`0\le a< h`$. There is no ordering condition on these entries.

An element $`i`$ of the [index set](grh_weyl_index_fam.md) $`I_{n,\kappa}`$ assigns to each $`\tau`$ a filling $`T_\tau`$ that belongs to the chosen standard set for $`(n_\tau,r_\tau,\kappa_\tau)`$. The definition uses the underlying fillings. We write $`b_i^{R,n,\kappa}`$ for the element of the polynomial ring $`R[Y_{b,c}\mid b\in B,\ c\in\mathbb N]`$ given by

```math
b_i^{R,n,\kappa}=\prod_{\tau\in\Phi}\prod_{h=0}^{r_\tau-1}\prod_{j=0}^{\kappa_\tau(h)-1}\det\!\left(Y_{(\tau,T_\tau(h,j,a)),c}\right)_{0\le a,c< h}.
```

Each determinant uses the rows in the order given by the filling and the first $`h`$ columns, numbered from zero. Empty products and the determinant of a $`0\times0`$ matrix equal $`1`$.

For row set $`A`$, height bound $`N\in\mathbb N`$, and multiplicities $`k\colon\mathbb N\to\mathbb N`$, the chosen standard set is a finite set of fillings fixed by a choice: it is a [standard tableau set](grh_is_std_tableau_set.md) for $`(A,N,k)`$ if such a set exists, and an unspecified finite set of fillings otherwise. Being a standard tableau set requires both of the following.

- For every commutative ring $`S`$, write $`\Delta_T`$ for the same product of determinants in $`S[Y_{u,c}\mid u\in A,\ c\in\mathbb N]`$, using the row labels $`T(h,j,a)`$ directly (the [tableau polynomial](grh_tableau_poly.md) of $`T`$). The family indexed by the chosen set $`s`$ is linearly independent over $`S`$, and $`\Delta_T`$ belongs to its $`S`$-linear span for every filling $`T`$.
- For every $`M\in\mathbb N`$, every bijection $`e\colon\{0,\ldots,M-1\}\to A`$, and every $`x\colon A\to\mathbb C`$, the following identity holds, with $`\ell(t)=\sum_{t< h< N}k(h)`$ for $`t\in\mathbb N`$.

```math
\left(\sum_{T\in s}\prod_{h=0}^{N-1}\prod_{j=0}^{k(h)-1}\prod_{a=0}^{h-1}x(T(h,j,a))\right)\mathrm{Alt}_M(x\circ e,0)=\mathrm{Alt}_M(x\circ e,\ell).
```

Here $`0`$ is the zero function on $`\mathbb N`$. For $`z\colon\{0,\ldots,M-1\}\to\mathbb C`$ and $`L\colon\mathbb N\to\mathbb N`$, the [alternant](grh_alternant.md) is defined by

```math
\mathrm{Alt}_M(z,L)=\begin{cases}\det\!\left(z(p)^{L(M-1-q)+q}\right)_{0\le p,q< M},&L(M)=0,\\0,&L(M)\ne0.\end{cases}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L106-L106)

```lean
/-- For a family i of chosen standard fillings, the polynomial that is the product over places τ
of the minor product of i_τ in the rows of block τ. -/
def nablaBasis (i : WeylIndexFam n κ) := ∏ τ, tableauPoly (m := Σ τ, n τ) R (Sigma.mk τ) (i τ).1
```
