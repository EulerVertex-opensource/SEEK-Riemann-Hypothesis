---
type: definition
title: "Rank-$`n`$ skew of a function on similarity classes"
status: draft
depends_on: [grh_hall, grh_block_average, grh_fin_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.skew"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "227-227"
  statement_hash: "d3c4ed9ebd2e"
  proof_hash: "11a36e324e6c"
uses_definitions: []
---

## Statement

Let $`k`$ be a field, let $`n\in\mathbb N`$, and let $`F,H\colon\mathrm{Sim}(k)\to\mathbb C`$. Here $`\mathrm{Sim}(k)`$ is the set of similarity classes: the pairs $`(m,A)`$ with $`m\in\mathbb N`$ and $`A\in\mathrm{End}_k(k^m)`$, modulo conjugation by $`k`$-linear isomorphisms. Write $`[T]`$ for the similarity class of an endomorphism $`T`$ of any finite-dimensional $`k`$-vector space, obtained by expressing $`T`$ in a basis.

For a complex-valued function $`u`$ on a set $`S`$, write $`\mathbb E_{s\in S}u(s)`$ for the [average](grh_fin_mean.md) of $`u`$: the sum of $`u`$ over its support when the support is finite (and zero otherwise), divided by the cardinality $`|S|`$ viewed in $`\mathbb C`$, where $`|S|`$ is taken to be $`0`$ when $`S`$ is infinite. For finite nonempty $`S`$ this is the ordinary average. For empty or infinite $`S`$ it is zero, since then $`|S|=0`$ and division by zero in $`\mathbb C`$ is defined to be zero.

We write $`F^{\perp}_nH\colon\mathrm{Sim}(k)\to\mathbb C`$ for the rank-$`n`$ skew of $`H`$ by $`F`$, defined as follows. For classes $`a,b`$, let $`A`$ on $`V=k^m`$ and $`B`$ on $`W=k^r`$ be fixed representatives of $`a`$ and $`b`$. For $`X\in\mathrm{Hom}_k(W,V)`$ let $`T_{A,B,X}`$ be the endomorphism of $`W\times V`$ given by $`T_{A,B,X}(w,v)=(Bw,Xw+Av)`$. Define the [block average](grh_block_average.md) by

```math
\mathrm{Av}H(a,b)=\mathbb E_{X\in\mathrm{Hom}_k(W,V)}\, H([T_{A,B,X}]).
```

Then for every $`a\in\mathrm{Sim}(k)`$,

```math
(F^{\perp}_nH)(a)=\mathbb E_{g\in\mathrm{GL}_n(k)}\left(\overline{F([g])}\,\mathrm{Av}H(a,[g])\right),
```

where $`g`$ is viewed as an endomorphism of $`k^n`$ in $`[g]`$. Here $`\mathrm{GL}_0(k)`$ is the singleton group of automorphisms of the zero vector space. If $`k`$ is infinite and $`n>0`$, the outer mean is zero because $`\mathrm{GL}_n(k)`$ is infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L227-L227)

```lean
/-- The function sending a class a to the mean over b in GL_n(k) of conj F(b) times the block
average `Hall.blockAverage` of H at (a, b). -/
def Hall.skew : Hall k := (F.rankInner n <| H.blockAverage ·)
```
