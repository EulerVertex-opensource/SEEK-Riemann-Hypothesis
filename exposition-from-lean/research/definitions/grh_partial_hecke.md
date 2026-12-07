---
type: definition
title: "Partial Hecke operator"
status: draft
depends_on: [grh_partial_cosets, grh_hecke_gl]
uses_definitions: [grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "partialHecke"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "76-76"
  statement_hash: "a83906444d64"
  proof_hash: "db6c6e6ae2e7"
---

## Statement

Let $`E`$ be a number field, let $`w`$ be a finite place of $`E`$, and write $`E_w`$ for its completion and $`\mathcal O_w`$ for the ring of integers of $`E_w`$. Let $`N\in\mathbb N`$, put $`I=\{0,\ldots,N-1\}`$ (empty when $`N=0`$), and set $`G=\mathrm{GL}_I(E_w)`$ and let $`K_w=\mathrm{GL}_I(\mathcal O_w)\subseteq G`$ be the integral general linear subgroup. Thus $`K_w`$ consists of the matrices in $`G`$ whose entries and inverse entries lie in $`\mathcal O_w`$. Let $`V`$ be a complex vector space and let $`\rho`$ be a complex representation of $`G`$ on $`V`$.

For any $`r,j\in\mathbb N`$, let $`P^r_j\subseteq G`$ be the [partial Hecke locus](grh_partial_cosets.md), defined by the following conditions on $`g`$, using the multiplicatively written valuation $`v`$ of $`E_w`$ and the notation $`\exp(k)`$ for the value corresponding to the integer $`k`$:

```math
\begin{aligned}
&\forall a,b\in I,\quad v(g_{ab})\le 1,\\
&\forall a,b\in I,\quad v((g^{-1})_{ab})\le \exp(1),\\
&v(\det g)=\exp(-j),\\
&\forall b,a\in I,\quad b< r\ \Longrightarrow\ v((g^{-1})_{ab})\le 1.
\end{aligned}
```

For each pair $`(G,K_w)`$, use the section $`s\colon G/K_w\to G`$ already fixed in the definition of the [local Hecke operator](grh_hecke_gl.md), and take $`\tilde q=s(q)`$ as the representative of each coset $`q\in G/K_w`$ in the partial sum. We write $`T^r_j`$ for the partial Hecke operator, the complex-linear endomorphism of $`V`$ given by

```math
T^r_j=\sum_{q\in G/K_w}^{\mathrm f}\mathbf 1_{P^r_j}(\tilde q)\,\rho(\tilde q).
```

This is the Hecke operator attached to the indicator of $`P^r_j`$. The indicator takes the complex value $`1`$ on $`P^r_j`$ and $`0`$ elsewhere. The superscript $`\mathrm f`$ means that the sum is taken over the nonzero endomorphism terms when there are finitely many such terms, and is defined to be the zero endomorphism when there are infinitely many.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/HeckeCounts.lean#L76-L76)

```lean
/-- The sum of ρ(g) over the lattices g𝒪^N of `partialCosets` r j: the operator T^r_j. -/
noncomputable def partialHecke r j := heckeFun ρ (Kw ..) ((partialCosets r j).indicator 1)
```
